# Python Environments

A centralized, reproducible registry for Python environments used across data engineering, credit risk, machine learning, deep learning, and application development.

**Design:** Conda-first, platform-aware, offline-ready. `uv` is optional for isolated pure-Python projects; it is not used to manage the same Conda environment.

## Environments

| Environment | Purpose | Definition |
|---|---|---|
| `env_data` | Data engineering, ETL, DB2/MSSQL connectivity, Parquet and analytics | [`environments/env_data.yml`](environments/env_data.yml) |
| `env_risk` | Credit risk, IFRS 9, Basel IRB, econometrics and scorecards | [`environments/env_risk.yml`](environments/env_risk.yml) |
| `env_ml` | Classical machine learning and model interpretation | [`environments/env_ml.yml`](environments/env_ml.yml) |
| `env_dl` | PyTorch deep learning; validate CPU/GPU runtime separately | [`environments/env_dl.yml`](environments/env_dl.yml) |
| `env_dev` | APIs, automation, testing and developer tooling | [`environments/env_dev.yml`](environments/env_dev.yml) |

## Quick start

Install [Miniforge](https://github.com/conda-forge/miniforge) or a compatible Conda distribution, then run in PowerShell:

```powershell
conda env create -f environments/env_data.yml
conda activate env_data
python -m ipykernel install --user --name env_data --display-name "Python (env_data)"
```

Create another environment by replacing `env_data` with `env_risk`, `env_ml`, `env_dl`, or `env_dev`.

## Documentation

- **[Read the documentation website](https://nguyenngocbinh.github.io/python-environments/)**
- [Installation and daily usage](docs/usage.md)
- [Offline deployment](docs/offline.md)
- [Environment catalog](docs/environments.md)
- [Dependency policy](docs/policy.md)

## GitHub Pages setup

The repository includes a MkDocs Material site and a GitHub Actions deployment workflow. In repository Settings → Pages, set **Build and deployment → Source** to **GitHub Actions**. The workflow then builds and deploys the site on pushes affecting `docs/` or `mkdocs.yml`, and can also be run manually from Actions.

## Repository policy

- Environment YAML files are human-maintained desired-state definitions.
- Lock files are generated per target platform; Windows and Linux locks are not interchangeable.
- Offline package archives and installed environments are not committed to Git. Store them in an approved internal artifact/file repository.
- Validate native dependencies and drivers on the actual target OS. Test `ibm_db`, DB2 client/runtime, ODBC drivers, PyArrow and GPU runtime on the destination server.
- Do not store credentials, tokens, private connection strings or proprietary data in this repository.

See [Contributing](docs/contributing.md) before changing environment definitions.
