# Environment catalog

All starter definitions currently target Python 3.11 and include `keyring` for OS-backed credential storage. Package versions are resolved when creating a development environment; production and offline deployments must use reviewed, platform-specific locks.

## env_data

Data ingestion, transformation, database connectivity and file processing. Includes Pandas, Polars, NumPy, PyArrow, DuckDB, SQLAlchemy and database drivers for DB2, Oracle and SQL Server.

- DB2: `ibm_db` (pip). Validate its wheel and DB2 client/runtime requirements on each target OS.
- Oracle: `oracledb` (pip), the current Python driver. Thin mode connects without installing Oracle Client for supported connection features. Thick mode requires a separately installed Oracle Client / Instant Client that matches the Python process architecture and target OS. SQLAlchemy is already included and can use the `oracle+oracledb` dialect.
- SQL Server: `pyodbc` (Conda). The Microsoft ODBC Driver is a separate machine-level prerequisite.

[Environment definition](https://github.com/nguyenngocbinh/python-environments/blob/main/environments/env_data.yml)

## env_risk

Statistical analysis, econometrics, credit scorecards and model development: SciPy, Statsmodels, ARCH, scikit-learn, Optbinning, ScorecardPy and Lifelines.

[Environment definition](https://github.com/nguyenngocbinh/python-environments/blob/main/environments/env_risk.yml)

## env_ml

Classical machine learning, gradient boosting, hyperparameter optimization and explainability: scikit-learn, XGBoost, LightGBM, CatBoost, SHAP and Optuna.

[Environment definition](https://github.com/nguyenngocbinh/python-environments/blob/main/environments/env_ml.yml)

## env_dl

Deep learning and transformer workflows, with PyTorch as the default framework. This is a starter definition, not a validated GPU deployment. Select and pin the PyTorch build after checking target OS, Python ABI, NVIDIA driver and GPU. Maintain separate CPU/GPU locks where needed.

[Environment definition](https://github.com/nguyenngocbinh/python-environments/blob/main/environments/env_dl.yml)

## env_dev

FastAPI, HTTP clients, Pydantic, testing, linting and type checking.

[Environment definition](https://github.com/nguyenngocbinh/python-environments/blob/main/environments/env_dev.yml)

## When to create a project-specific environment

Start with the closest standard environment. Create a project-specific environment only when incompatible dependency versions, a distinct runtime/driver stack, stronger isolation or a separately controlled production release requires it. Keep project-specific definitions and locks with the project or add a reviewed profile here.
