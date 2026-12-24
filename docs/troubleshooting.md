# Troubleshooting

## Package solve fails

Check configured channels, proxy/network access, Python version and target OS support. Recreate from a clean definition where possible. Pin a compatible version only after checking package metadata and testing.

## Offline install reports missing packages

An explicit specification lists package builds but does not contain binaries. Rebuild the local channel or wheelhouse for the exact target platform, including transitive dependencies.

## `ibm_db` cannot import

Check Python architecture, wheel availability, DB2 client/runtime libraries, PATH and vendor installation requirements. Test on the actual server.

## `pyodbc` cannot connect

`pyodbc` is the Python binding, not the SQL Server ODBC driver. Install the correct Microsoft ODBC driver and verify architecture, DSN and connection settings.

## PyTorch does not detect GPU

Check NVIDIA driver, GPU capability, PyTorch build and CUDA runtime compatibility:

```powershell
python -c "import torch; print(torch.__version__); print(torch.cuda.is_available())"
nvidia-smi
```

Do not install a random CUDA Toolkit version before identifying the required PyTorch runtime/build.

## Environments differ across machines

Compare OS/architecture, Python version, channels, explicit specifications and external drivers. Generate locks separately for each platform.
