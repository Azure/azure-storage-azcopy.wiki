## Getting Started
The `load` command (only available on Linux) can copy data into an empty Azure Blob Container and store it in Microsoft's Avere Cloud FileSystem (CLFS) format. The proprietary CLFS format is used by the Azure HPC Cache and Avere vFXT for Azure products.

The command relies on a Python-based extension called CLFSLoad. Before running the `load` command, install the extension with:
```
pip3 install clfsload~=1.0.23
```

To validate that the extension is installed correctly and accessible in your PATH, run:
```
CLFSLoad.py
```

If you encounter any issue, please try the steps listed [here](https://github.com/microsoft/Avere-CLFSLoad#installation).

## Examples
Please refer to the in-app help message:
```
azcopy load clfs -h
```

## Coming soon
The load clfs functionality will be re-implemented inside AzCopy, and there won't be a need to install the extension.

## Note
This is a preview release of the load command. Please report any issues on the AzCopy Github repo.