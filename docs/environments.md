# Environment catalog

All starter definitions currently target Python 3.11. Package versions are resolved when creating a development environment; production and offline deployments must use reviewed, platform-specific locks.

## env_data

Data ingestion, transformation, database connectivity and file processing. Includes Pandas, Polars, NumPy, PyArrow, DuckDB, SQLAlchemy and ODBC connectivity. The `ibm_db` driver is installed through pip in this starter definition. Validate its wheel, DB2 client/runtime requirements and target-server compatibility before release.

[Environment definition](../environments/env_data.yml)

## env_risk

Statistical analysis, econometrics, credit scorecards and model development: SciPy, Statsmodels, ARCH, scikit-learn, Optbinning, ScorecardPy and Lifelines.

[Environment definition](../environments/env_risk.yml)

## env_ml

Classical machine learning, gradient boosting, hyperparameter optimization and explainability: scikit-learn, XGBoost, LightGBM, CatBoost, SHAP and Optuna.

[Environment definition](../environments/env_ml.yml)

## env_dl

Deep learning and transformer workflows, with PyTorch as the default framework. This is a starter definition, not a validated GPU deployment. Select and pin the PyTorch build after checking target OS, Python ABI, NVIDIA driver and GPU. Maintain separate CPU/GPU locks where needed.

[Environment definition](../environments/env_dl.yml)

## env_dev

FastAPI, HTTP clients, Pydantic, testing, linting and type checking.

[Environment definition](../environments/env_dev.yml)

## When to create a project-specific environment

Start with the closest standard environment. Create a project-specific environment only when incompatible dependency versions, a distinct runtime/driver stack, stronger isolation or a separately controlled production release requires it. Keep project-specific definitions and locks with the project or add a reviewed profile here.
