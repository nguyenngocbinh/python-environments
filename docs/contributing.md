# Contributing

1. Create a branch for the change.
2. Edit the smallest relevant environment definition or documentation page.
3. Explain why each dependency is required.
4. Test environment resolution on the target OS/platform.
5. Run import checks and `python -m pip check`.
6. Regenerate relevant platform lock files.
7. Update compatibility notes and offline package manifests when deployment is affected.
8. Open a pull request for review.

Do not commit installed environments, package caches, wheelhouses, database data or secrets.

Suggested validation:

```powershell
conda env create -f environments/env_data.yml
conda run -n env_data python -m pip check
conda run -n env_data python -c "import pandas, polars, pyarrow, duckdb"
```
