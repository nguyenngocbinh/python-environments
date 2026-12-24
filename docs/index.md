# Python Environment Registry

A central registry for reproducible Python environments used in data engineering, quantitative risk, machine learning, deep learning and application development.

## Environment catalog

| Environment | Scope |
|---|---|
| [env_data](environments.md#env_data) | ETL, DataFrames, DB2, SQL Server, Parquet and DuckDB |
| [env_risk](environments.md#env_risk) | IFRS 9, Basel IRB, PD/LGD/EAD, econometrics and scorecards |
| [env_ml](environments.md#env_ml) | Classical ML, boosting, tuning and explainability |
| [env_dl](environments.md#env_dl) | PyTorch and deep learning |
| [env_dev](environments.md#env_dev) | APIs, automation, testing and developer tools |

## Guides

- [Installation and daily usage](usage.md)
- [Offline deployment](offline.md)
- [Dependency policy](policy.md)
- [Troubleshooting](troubleshooting.md)
- [Contributing](contributing.md)

## Important

A successful install on a development workstation does not prove compatibility on an offline server. Test each environment on its target operating system and architecture, including DB2/ODBC client libraries and NVIDIA drivers where applicable.
