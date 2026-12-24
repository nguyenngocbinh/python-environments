# Offline deployment

## Principles

1. Build for the exact target OS, architecture and Python ABI. Windows and Linux artifacts are not interchangeable.
2. Resolve and test dependencies on a connected build machine that matches the target platform as closely as possible.
3. Transfer package files using the organization's approved file-transfer process.
4. Keep package binaries, caches and environment archives outside Git, in an approved internal artifact/file repository.
5. Test installation and imports on the actual offline server before declaring a release deployable.

## Conda workflow

On a connected machine matching the target platform, create and test the environment, then export an explicit specification:

```powershell
conda env create -f environments/env_data.yml
conda list -n env_data --explicit > env_data-win-64-explicit.txt
```

The explicit specification records exact package URLs/builds; it does not contain the package binaries. It is not a standalone offline installer.

Prepare a local Conda channel or package cache with every required package and transitive dependency. Include platform subdirectories such as `win-64` and `noarch`, and generate/validate channel metadata as required. On the offline target, configure Conda to use only the local channel and offline mode. Validate the exact channel layout and installation command in a disposable environment before production use.

## Pip wheelhouse

For pip-only packages, prepare a wheelhouse on a compatible connected machine. Prefer binary wheels:

```powershell
python -m pip download --only-binary=:all: -r requirements-pip.txt -d wheelhouse
```

Transfer the wheelhouse and install without an index:

```powershell
python -m pip install --no-index --find-links D:/offline-repo/wheelhouse -r requirements-pip.txt
```

If no compatible wheel exists, build it in a controlled environment matching the target, or choose a supported Conda package. Do not assume a wheel built on Windows 11 is compatible with Windows Server 2016.

## Database and GPU dependencies

- DB2: verify the `ibm_db` package, DB2 client/runtime libraries, architecture and required environment variables on the destination server.
- Oracle: include the `oracledb` wheel and its dependencies in the pip wheelhouse. Thin mode does not require Oracle Client for supported features. If the application uses Thick mode, Oracle Client / Instant Client is a separate external binary prerequisite: transfer and install the matching client on the target server, configure its library path as required, and test `oracledb.init_oracle_client()` on that server. The client is not supplied by the Python wheel.
- SQL Server: `pyodbc` is the Python binding, not the Microsoft ODBC driver. Install and validate the correct ODBC driver separately.
- GPU: NVIDIA driver is installed at machine level. Select PyTorch/CUDA runtime packages for the exact OS, Python and driver combination. Keep CPU and GPU locks separate if both are deployed.

## Release checklist

- [ ] Target OS and architecture are recorded.
- [ ] Python version and package builds are pinned.
- [ ] All Conda packages and pip wheels are present in the offline repository.
- [ ] External DB2, Oracle and SQL Server client/driver prerequisites are documented and staged where required.
- [ ] Installation requires no public package index or remote Conda channel.
- [ ] Environment creation succeeds on a clean offline test machine.
- [ ] `python -m pip check` and import tests pass.
- [ ] DB2/Oracle/ODBC/GPU integration tests pass where applicable.
- [ ] Package manifest and checksums are retained with the release.
