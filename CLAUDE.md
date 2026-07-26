# CLAUDE.md

Guidance for AI assistants working in this repository.

## What this project is

The OpenBB Platform is financial-data infrastructure: a **standardization layer**
over ~35 data providers, exposed both as a Python package (`from openbb import
obb`) and as a FastAPI REST API. It is a multi-package Poetry monorepo — `core`
plus dozens of independently versioned `openbb-*` extension and provider
packages.

The authoritative developer guide is
[`openbb_platform/CONTRIBUTING.md`](openbb_platform/CONTRIBUTING.md). Read it
before making non-trivial changes; this file summarizes and points into it.

## Layout

```
openbb_platform/
  core/openbb_core/
    provider/
      abstract/           QueryParams, Data, Fetcher — the extension contract
      standard_models/    The standardized models, owned by the OpenBB team
    app/                  Router, command runner, OBBject, user settings, static
                          package generation
    api/rest_api.py       The FastAPI app
  core/openbb/package/    GENERATED Python interface — never commit files here
                          (a pre-commit hook rejects anything but __init__.py)
  extensions/             Feature/router extensions: equity, economy, crypto,
                          currency, derivatives, etf, fixedincome, index, news,
                          commodity, regulators, technical, quantitative,
                          econometrics, famafrench, devtools, mcp_server,
                          platform_api
  providers/              One package per data source: fmp, intrinio, polygon-era
                          providers, sec, fred, yfinance, alpha_vantage, tiingo,
                          cboe, ecb, oecd, imf, eia, bls, finra, finviz, …
  obbject_extensions/     charting — extends the OBBject result object
  dev_install.py          Wires every local package into one editable install
cli/                      The OpenBB CLI package
cookiecutter/             Templates for new extensions (excluded from ruff)
examples/, assets/, build/, desktop/
ruff.toml, pytest.ini, .pre-commit-config.yaml     Repo-wide tooling config
```

## Development setup

```bash
python openbb_platform/dev_install.py        # editable install of all local packages
```

Rebuild the generated Python interface after adding/removing an extension or
changing a router signature:

```bash
python -c "import openbb; openbb.build()"
```

Run the REST API:

```bash
uvicorn openbb_platform.core.openbb_core.api.rest_api:app --host 0.0.0.0 --port 8000 --reload
```

## Test and lint

```bash
pytest openbb_platform -m "not integration"   # unit tests
pytest openbb_platform -m integration         # integration tests (API must be running
                                              # for the API-interface tests)
pytest openbb_platform                        # both
```

Markers declared in `pytest.ini`: `integration`, `linux` (tests unstable on
Windows). `testpaths` covers `tests` and `openbb_platform/**/tests`.

Test scaffolding generators (run from the repo root):

```bash
python openbb_platform/providers/tests/utils/unit_tests_generator.py
pytest <path_to_unit_test_file> --record=all        # record provider cassettes
python openbb_platform/extensions/tests/utils/integration_tests_generator.py
python openbb_platform/extensions/tests/utils/integration_tests_api_generator.py
```

Generated tests usually need hand-tweaking; there are meta-tests asserting the
generated integration tests cover every provider and parameter.

Lint/format — everything runs through pre-commit:

```bash
pre-commit install
pre-commit run --all-files
```

The hook set is black, ruff, pydocstyle, pylint, mypy
(`--ignore-missing-imports --scripts-are-modules --check-untyped-defs`),
codespell, detect-secrets (baseline `.secrets.baseline`), nbstripout, and the
generated-file guard.

Import time is a tracked concern:

```bash
cd openbb_platform && python -X importtime openbb/__init__.py 2> import.log && tuna import.log
```

## Conventions

- **Ruff config is `ruff.toml`**: line length **122**, target py310, numpy
  docstring convention, and a broad `select` including `D`, `S` (bandit), `T20`
  (no stray prints), `UP`, `I`, `SIM`, and pylint families. Per-file ignores
  allow `assert` in tests and unused imports in `__init__.py`.
- **Import aliases are enforced**: `np`, `pd`, `plt`, `sns`, and `obb` for
  `openbb`.
- **Never commit generated code.** `openbb_platform/core/openbb/package/` is
  produced by `openbb.build()`; only its `__init__.py` may be tracked.
- **Branch naming**: `feature/<name>` or `hotfix/<name>`, and PRs target
  **`develop`**, not `main`.
- Standard models under
  `core/openbb_core/provider/standard_models/` are maintained by the OpenBB
  team — adding a field there is a deliberate, reviewed change.

## Adding a data point (the core workflow)

1. Check whether a standard model already exists in
   `core/openbb_core/provider/standard_models/`. If so, inherit from it; a
   provider model that extends a standard model gets standardization for free.
2. In the provider package, define `<Provider><Model>QueryParams` (inheriting
   the standard `QueryParams`) and `<Provider><Model>Data` (inheriting the
   standard `Data`). Fields shared by two or more providers belong in the
   standard model; provider-specific ones stay local and `Optional`.
   CamelCase→snake_case mapping is automatic; anything else needs an explicit
   alias (e.g. `o` → `open`).
3. Implement the `Fetcher` using the **TET pattern**:
   - `transform_query(params: Dict[str, Any]) -> QueryParams` — validate and
     normalize inputs (e.g. default an empty date to today).
   - `extract_data(query, credentials, **kwargs) -> Dict` — the actual request.
   - `transform_data(query, data, **kwargs) -> List[Data]` — map raw response to
     the data model.
4. Register the fetcher in the provider package's `__init__.py` so it is
   discoverable.
5. Generate and record unit tests; regenerate the integration tests.
6. Rebuild the static package (`openbb.build()`).

## Error-handling contract

| Status | Exception | Meaning |
|--------|-----------|---------|
| 400 | `OpenBBError` or a subclass (e.g. `EmptyDataError`) | Deliberate, user-facing error |
| 422 | `ValidationError` | Query validation — raised automatically by pydantic |
| 500 | anything else (`ValueError`, …) | Unexpected; treat as a bug |

Raise `OpenBBError` subclasses for expected failure modes; anything uncaught
surfaces as a 500.

## Notes

- Dependency management is **Poetry per package**, with `dev_install.py`
  rewriting the root `pyproject.toml` to path-based develop dependencies. Don't
  hand-edit the generated local-deps block.
- Every extension and provider is published to PyPI separately, so a change
  confined to one provider does not require touching core.
- `obbject_extensions/charting` extends result objects rather than adding
  commands — the pattern to follow for output-side features.
- Python floor is 3.10.
