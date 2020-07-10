## Getting Started
The `load` command (only available on Linux) can copy data into an empty Azure Blob Container and store it in Microsoft's Avere Cloud FileSystem (CLFS) format. The proprietary CLFS format is used by the Azure HPC Cache and Avere vFXT for Azure products.

This command is a simple option for moving existing data to cloud storage for use with specific Microsoft high-performance computing cache products.
Because these products use a proprietary cloud filesystem format to manage data, that data cannot be loaded through the native copy command.
Instead, the data must be loaded through the cache product itself OR via this load command, which uses the correct proprietary format.
This command lets you transfer data without using the cache - for example,
to pre-populate storage or to add files to a working set without increasing cache load.

The command relies on a Python-based extension called CLFSLoad. Before running the `load` command, install the extension with:
```
pip3 install clfsload~=1.0.23 # For AzCopy 10.5
```

To validate that the extension is installed correctly and accessible in your PATH, run:
```
CLFSLoad.py
```

If you encounter any issue, please try the steps listed [here](https://github.com/microsoft/Avere-CLFSLoad#installation).

## Usage:
```
azcopy load clfs [local dir] [container URL] [flags]
```

## Examples
Load an entire directory with a SAS:
```
azcopy load clfs "/path/to/dir" "https://[account].blob.core.windows.net/[container]?[SAS]" --state-path="/path/to/state/path"
```

Please refer to the in-app help message for more info:
```
azcopy load clfs -h
```

## Coming soon
The load clfs functionality will be re-implemented inside AzCopy, and there won't be a need to install the extension.

## Note
This is a preview release of the load command. Please report any issues on the AzCopy Github repo.