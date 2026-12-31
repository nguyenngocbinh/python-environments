# Dependency and version policy

## Naming

Use lowercase environment names with the `env_` prefix: `env_data`, `env_risk`, `env_ml`, `env_dl` and `env_dev`.

## Python version

Python 3.11 is the current baseline. A Python minor-version upgrade requires compatibility testing and regenerated locks for every supported platform.

## Definitions and locks

- Edit `environments/*.yml` through a pull request.
- Generate locks from reviewed definitions for each target platform.
- Production deployments must use reviewed locks, not an unconstrained solve on the server.
- Retain package build identifiers and hashes where supported.
- `conda env export --from-history` is a human-readable history, not an exact lock.

## Conda and pip

Prefer Conda packages for compiled scientific dependencies and system libraries. Use pip only when a suitable Conda package is unavailable or the package is intentionally distributed through PyPI. Install Conda dependencies before pip dependencies. Avoid repeatedly mixing package managers after environment creation.

## uv

uv is supported for independent pure-Python projects. It must not independently synchronize dependencies in an environment governed by Conda.

## Compatibility

Record tested OS, architecture, Python, Conda, package lock, DB2 client, ODBC driver and GPU driver combinations. Do not infer compatibility from installation on a different OS release.

## Credential storage

- Include `keyring` in every standard environment for application-level access to OS-backed credential stores.
- Use OS credential backends (for example Windows Credential Manager) or an explicitly approved secret manager for unattended services.
- Do not use plaintext keyring backends or silently fall back to them on headless systems.
- Keep service identifiers and usernames in configuration; keep the corresponding secrets in the credential store.

## Security

Never commit API keys, passwords, connection strings, private datasets, database extracts or internal certificates.
