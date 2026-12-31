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

## 6. Secure password management with keyring

All standard environments include `keyring` for storing and retrieving credentials through the operating system's credential store. Do not put passwords, API tokens or connection strings in source code, YAML files, notebooks, shell history or environment definitions.

### Store a database password (PowerShell)

Activate the environment, then store a password interactively. The password is prompted securely and is not included in the command line:

```powershell
conda activate env_data
python -c "import getpass, keyring; keyring.set_password('TPBANK_DB2', 'my_user', getpass.getpass('Password: '))"
```

Retrieve it in Python when creating a database connection:

```python
import keyring

db_password = keyring.get_password("TPBANK_DB2", "my_user")
if db_password is None:
    raise RuntimeError("No password is stored for TPBANK_DB2 / my_user")

# Pass db_password to the database driver without logging it.
```

Use a stable service name (for example `TPBANK_DB2`, `TPBANK_MSSQL` or `ORACLE_PROD`) and a username as the account key. The same lookup must use the same service and username. The credential is stored in the current user's OS credential backend (for Windows, normally Windows Credential Manager); each Windows user account has its own credential store.

### List and delete credentials

```python
import keyring

# Remove a saved credential when it is no longer needed.
keyring.delete_password("TPBANK_DB2", "my_user")
```

Keyring does not provide a safe general-purpose way to list all stored passwords. Keep a separate non-secret inventory of service names and usernames if needed.

For headless Linux or servers, verify the configured keyring backend before using it. Do not silently fall back to plaintext storage. Use an approved secret manager or a deliberately configured OS-backed backend in unattended jobs.

## 7. Export package information

```powershell
conda env export -n env_data --from-history > environment-history.yml
conda list -n env_data --explicit > env_data-win-64-explicit.txt
```

An explicit export is platform-specific. Do not reuse a Windows explicit file on Linux. For reproducible deployments, generate reviewed platform locks with [conda-lock](https://conda.github.io/conda-lock/).

## 7. Optional uv usage

Use uv for a separate pure-Python project when useful. Do not point uv at an environment already managed by Conda and independently synchronize the same dependencies. See [uv documentation](https://docs.astral.sh/uv/).
