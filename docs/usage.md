# Installation and daily usage

## 1. Install Conda

Install [Miniforge](https://github.com/conda-forge/miniforge). Do not install project dependencies into the `base` environment.

## 2. Create an environment

Run from the repository root in PowerShell:

```powershell
conda env create -f environments/env_data.yml
conda activate env_data
python --version
python -m pip check
```

Replace `env_data` with `env_risk`, `env_ml`, `env_dl` or `env_dev` to create another profile.

## 3. Update an environment

```powershell
conda env update -n env_data -f environments/env_data.yml --prune
```

Review the YAML before using `--prune`; it removes packages not declared in the environment definition.

## 4. Register a Jupyter kernel

```powershell
conda activate env_risk
python -m ipykernel install --user --name env_risk --display-name "Python (env_risk)"
```

Repeat with the environment name you need.

## 5. Validate imports

```powershell
python -c "import numpy, pandas, polars, pyarrow, duckdb; print('data stack OK')"
python -m pip check
```

For database environments, test driver discovery and a real connection using approved credentials. Never commit credentials here.

## 6. Export package information

```powershell
conda env export -n env_data --from-history > environment-history.yml
conda list -n env_data --explicit > env_data-win-64-explicit.txt
```

An explicit export is platform-specific. Do not reuse a Windows explicit file on Linux. For reproducible deployments, generate reviewed platform locks with [conda-lock](https://conda.github.io/conda-lock/).

## 7. Optional uv usage

Use uv for a separate pure-Python project when useful. Do not point uv at an environment already managed by Conda and independently synchronize the same dependencies. See [uv documentation](https://docs.astral.sh/uv/).
