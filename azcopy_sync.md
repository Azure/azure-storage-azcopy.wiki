# azcopy sync

Replicate source to the destination location

## Synopsis


The last modified times are used for comparison. The file is skipped if the last modified time in the destination is more recent. 
Alternatively, you can use the --compare-hash flag to transfer only files which differ in their MD5 hash.  
The supported directions and forms of authorization are:

  - Local <-> Azure Blob / Azure File (Microsoft Entra ID or SAS)
  - Azure Blob <-> Azure Blob (Microsoft Entra ID SAS)
  - Azure Data Lake Storage <-> Azure Data Lake Storage (Microsoft Entra ID or SAS)
  - Azure File <-> Azure File (Source must include a SAS or is publicly accessible; SAS authorization should be used for destination)
  - Azure Blob <-> Azure File

The sync command differs from the copy command in several ways:

  1. By default, the recursive flag is true and sync copies all subdirectories. Sync only copies the top-level files inside a directory if the recursive flag is false.
  2. When syncing between virtual directories, add a trailing slash to the path (refer to examples) if there's a blob with the same name as one of the virtual directories.
  3. If the 'deleteDestination' flag is set to true or prompt, then sync will delete files and blobs at the destination that are not present at the source.

Advanced:
AzCopy does not support modifications to the source or destination during a transfer. 

Please note that if you don't specify a file extension, AzCopy automatically detects the content type of the files when uploading from the local disk, based on the file extension or content.

The built-in lookup table is small but on Unix it is augmented by the local system's mime.types file(s) if available under one or more of these names:
  
  - /etc/mime.types
  - /etc/apache2/mime.types
  - /etc/apache/mime.types

On Windows, MIME types are extracted from the registry.

By default, sync works off of the last modified times unless you override that default behavior by using the --compare-hash flag. 
So in the case of Azure File <-> Azure File, the header field Last-Modified is used instead of x-ms-file-change-time, 
which means that metadata changes at the source can also trigger a full copy.


## Usage

```bash
azcopy sync
```

## Examples

```bash

Sync a single file:

   - azcopy sync "/path/to/file.txt" "https://[account].blob.core.windows.net/[container]/[path/to/blob]"

Same as above, but also compute an MD5 hash of the file content, and then save that MD5 hash as the blob's Content-MD5 property. 

   - azcopy sync "/path/to/file.txt" "https://[account].blob.core.windows.net/[container]/[path/to/blob]" --put-md5

Sync an entire directory including its subdirectories (note that recursive is by default on):

   - azcopy sync "/path/to/dir" "https://[account].blob.core.windows.net/[container]/[path/to/virtual/dir]"
or
  - azcopy sync "/path/to/dir" "https://[account].blob.core.windows.net/[container]/[path/to/virtual/dir]" --put-md5

Sync only the files inside of a directory but not subdirectories or the files inside of subdirectories:

   - azcopy sync "/path/to/dir" "https://[account].blob.core.windows.net/[container]/[path/to/virtual/dir]" --recursive=false

Sync a subset of files in a directory (For example: only jpg and pdf files, or if the file name is "exactName"):

   - azcopy sync "/path/to/dir" "https://[account].blob.core.windows.net/[container]/[path/to/virtual/dir]" 
     --include-pattern="*.jpg;*.pdf;exactName"

Sync an entire directory but exclude certain files from the scope (For example: every file that starts with foo or ends with bar):

   - azcopy sync "/path/to/dir" 
     "https://[account].blob.core.windows.net/[container]/[path/to/virtual/dir]" --exclude-pattern="foo*;*bar"

Sync a single blob:

   - azcopy sync "https://[account].blob.core.windows.net/[container]/[path/to/blob]?[SAS]" 
     "https://[account].blob.core.windows.net/[container]/[path/to/blob]"

Sync a virtual directory:

   - azcopy sync "https://[account].blob.core.windows.net/[container]/[path/to/virtual/dir]?[SAS]" 
     "https://[account].blob.core.windows.net/[container]/[path/to/virtual/dir]" --recursive=true

Sync a virtual directory that has the same name as a blob (add a trailing slash to the path in order to disambiguate):

   - azcopy sync "https://[account].blob.core.windows.net/[container]/[path/to/virtual/dir]/?[SAS]" 
     "https://[account].blob.core.windows.net/[container]/[path/to/virtual/dir]/" --recursive=true

Sync an Azure File directory (same syntax as Blob):

   - azcopy sync "https://[account].file.core.windows.net/[share]/[path/to/dir]?[SAS]" 
     "https://[account].file.core.windows.net/[share]/[path/to/dir]" --recursive=true

Note: if include and exclude flags are used together, only files matching the include patterns are used, 
but those matching the exclude patterns are ignored.

```


## Options

| Flag | Type | Default | Description |
|------|------|---------|-------------|
| `--block-size-mb` | float64 | `0` | Use this block size (specified in MiB) when uploading to Azure Storage or downloading from Azure Storage. Default is automatically calculated based on file size. Decimal fractions are allowed (For example: 0.25). |
| `--check-md5` | string | `FailIfDifferent` | Specifies how strictly MD5 hashes should be validated when downloading. This option is only available when downloading. Available values include: NoCheck, LogOnly, FailIfDifferent, FailIfDifferentOrMissing. (default 'FailIfDifferent'). |
| `--compare-hash` | string | `None` | Inform sync to rely on hashes as an alternative to LMT. Missing hashes at a remote source will throw an error. (None, MD5) Default: None |
| `--cpk-by-name` | string | `` | Client provided key by name let clients making requests against Azure Blob storage an option to provide an encryption key on a per-request basis. Provided key name will be fetched from Azure Key Vault and will be used to encrypt the data |
| `--cpk-by-value` | bool | `false` | False by default. Client provided key by name let clients making requests against Azure Blob storage an option to provide an encryption key on a per-request basis. Provided key and its hash will be fetched from environment variables (CPK_ENCRYPTION_KEY and CPK_ENCRYPTION_KEY_SHA256 must be set). |
| `--delete-destination` | string | `false` | Defines whether to delete extra files from the destination that are not present at the source. Could be set to true, false, or prompt. If set to prompt, the user will be asked a question before scheduling files and blobs for deletion. (default 'false'). |
| `--dry-run` | bool | `false` | False by default. Prints the path of files that would be copied or removed by the sync command. This flag does not copy or remove the actual files. |
| `--exclude-attributes` | string | `` | (Windows only) Exclude files whose attributes match the attribute list. For example: A;S;R |
| `--exclude-path` | string | `` | Exclude these paths when comparing the source against the destination. This option does not support wildcard characters (*). Checks relative path prefix(For example: myFolder;myFolder/subDirName/file.pdf). |
| `--exclude-pattern` | string | `` | Exclude files where the name matches the pattern list. For example: *.jpg;*.pdf;exactName |
| `--exclude-regex` | string | `` | Exclude the relative path of the files that match with the regular expressions. Separate regular expressions with ';'. |
| `--follow-symlinks` | bool | `false` | Follow symbolic links when uploading from local file system.This flag is applicable only if destination is an NFS file share. Note: This flag is not supported for Azure Files SMB shares or Blob storage in case of sync |
| `--force-if-read-only` | bool | `false` | False by default. When overwriting an existing file on Windows or Azure Files, force the overwrite to work even if theexisting file has its read-only attribute set. |
| `--from-to` | string | `` | Source-to-destination combination. Required for NFS transfers; optional for SMB.Examples: LocalBlob, BlobLocal, LocalFileSMB, FileSMBLocal, BlobFile, FileBlob, LocaFileNFS, FileNFSLocal, FileNFSFileNFS, etc. |
| `--hardlinks` | string | `follow` | Specifies how hardlinks should be handled. This flag is only applicable when downloading from an Azure NFS file share, uploading to an Azure Files NFS share, or performing service-to-service copies involving Azure Files NFS. The supported options are 'follow' (default), 'skip' and 'preserve'. 'follow' means that the hardlinked files are transferred as separate files. 'skip' means that all the hardlinked files are skipped. 'preserve' means that hardlink relationships are maintained at the destination where supported. Note: When using 'preserve', the source and destination must be on a file system that supports hardlinks. Behavior may differ based on the transfer direction. For uploads or service-to-service transfers (Azure Files NFS as destination), out-of-scope hardlinks are preserved since file updates occur in place. For downloads (local filesystem as destination), out-of-scope hardlinks may be broken due to the default temp-file and rename behavior. |
| `--hash-meta-dir` | string | `` | When using `--local-hash-storage-mode=HiddenFiles` you can specify an alternate directory to store hash metadata files in (as opposed to next to the related files in the source) |
| `--include-attributes` | string | `` | (Windows only) Include only files whose attributes match the attribute list. For example: A;S;R |
| `--include-directory-stub` | bool | `false` | False by default, includes blobs with the hdi_isfolder metadata in the transfer. |
| `--include-pattern` | string | `` | Include only files where the name matches the pattern list. For example: *.jpg;*.pdf;exactName |
| `--include-regex` | string | `` | Include the relative path of the files that match with the regular expressions. Separate regular expressions with ';'. |
| `--include-root` | bool | `false` | Disabled by default. Enable to include the root directory's properties when persisting properties such as SMB or HNS ACLs. For persisting properties or permissions, use this flag in-tandem with respective preservation flag. |
| `--local-hash-storage-mode` | string | `XAttr` | Specify an alternative way to cache file hashes; valid options are: HiddenFiles (OS Agnostic), XAttr (Linux/MacOS only; requires user_xattr on all filesystems traversed @ source), AlternateDataStreams (Windows only; requires named streams on target volume) |
| `--mirror-mode` | bool | `false` | Disable last-modified-time based comparison and overwrites the conflicting files and blobs at the destination if this flag is set to true. Default is false. |
| `--posix-properties-style` | string | `Standard` | Accepted values: `standard` (default) and `amlfs`. Use this flag to specify the style of POSIX properties to preserve. `amlfs` will preserve POSIX property metadata compatible with Azure Managed Lustre File System. This flag must be used in-tandem with --preserve-posix-properties. |
| `--preserve-info` | bool | `false` | Specify this flag if you want to preserve properties during the transfer operation.The previously available flag for SMB (--preserve-smb-info) is now redirected to --preserve-info flag for both SMB and NFS operations. The default value is true for Windows when copying to Azure Files SMBshare and for Linux when copying to Azure Files NFS share. |
| `--preserve-permissions` | bool | `false` | False by default. Preserves ACLs between aware resources (Windows and Azure Files SMB or Data Lake Storage to Data Lake Storage)and permissions between aware resources(Linux to Azure Files NFS). For accounts that have a hierarchical namespace, your security principal must be the owning user of the target container or it must be assigned the Storage Blob Data Owner role, scoped to the target container, storage account, parent resource group, or subscription. For downloads, you will also need the --backup flag to restore permissions where the new Owner will not be the user running AzCopy. This flag applies to both files and folders, unless a file-only filter is specified (e.g. include-pattern). |
| `--preserve-posix-properties` | bool | `false` | False by default. 'Preserves' property info gleaned from stat or statx into object metadata. |
| `--preserve-symlinks` | bool | `false` | Preserve symbolic links when performing sync for NFS resources. This flag is only applicable when either the source or destination is an NFS file share. Note: This flag is not supported for Azure Files SMB shares or Blob storage, as symlinks are not supported in those services. |
| `--put-blob-size-mb` | float64 | `0` | Use this size (specified in MiB) as a threshold to determine whether to upload a blob as a single PUT requestwhen uploading to Azure Storage. The default value is automatically calculated based on file size.Decimal fractions are allowed (For example: 0.25). |
| `--put-md5` | bool | `false` | Create an MD5 hash of each file, and save the hash as the Content-MD5 property of the destination blob or file. (By default the hash is NOT created.) Only available when uploading. |
| `--recursive` | bool | `true` | True by default, look into sub-directories recursively when syncing between directories. (default true). |
| `--s2s-preserve-access-tier` | bool | `true` | Preserve access tier during service to service copy. Please refer to [Azure Blob storage: hot, cool, and archive access tiers](https://docs.microsoft.com/azure/storage/blobs/storage-blob-storage-tiers) to ensure destination storage account supports setting access tier. In the cases that setting access tier is not supported, please use s2sPreserveAccessTier=false to bypass copying access tier (default true). |
| `--s2s-preserve-blob-tags` | bool | `false` | False by default. Preserve index tags during service to service sync from one blob storage to another. |
| `--trailing-dot` | string | `` | 'Enable' by default to treat file share related operations in a safe manner. Available options: Enable, Disable, AllowToUnsafeDestination. Choose 'Disable' to go back to legacy (potentially unsafe) treatment of trailing dot files where the file service will trim any trailing dots in paths. This can result in potential data corruption if the transfer contains two paths that differ only by a trailing dot (ex: mypath and mypath.). If this flag is set to 'Disable' and AzCopy encounters a trailing dot file, it will warn customers in the scanning log but will not attempt to abort the operation. If the destination does not support trailing dot files (Windows or Blob Storage), AzCopy will fail if the trailing dot file is the root of the transfer and skip any trailing dot paths encountered during enumeration. |


## Global Options

These options are inherited from parent commands.

| Flag | Type | Default | Description |
|------|------|---------|-------------|
| `--cap-mbps` | float64 | `0` | Caps the transfer rate, in megabits per second. Moment-by-moment throughput might vary slightly from the cap. If this option is set to zero, or it is omitted, the throughput isn't capped. |
| `--check-version` | bool | `false` | Check if a newer AzCopy version is available. |
| `--disable-telemetry` | bool | `false` | Opt out of sending usage telemetry, including Azure Storage account names and pseudonymous installation and job identifiers. |
| `--log-level` | string | `INFO` | Define the log verbosity for the log file, available levels: DEBUG(detailed trace), INFO(all requests/responses), WARNING(slow responses), ERROR(only failed requests), and NONE(no output logs). (default 'INFO'). |
| `--output-level` | string | `default` | Define the output verbosity. Available levels: essential, quiet. |
| `--output-type` | string | `text` | Format of the command's output. The choices include: text, json. The default value is 'text'. |
| `--trusted-microsoft-suffixes` | string | `` | Specifies additional domain suffixes where Azure Active Directory login tokens may be sent. The default is '*.core.windows.net;*.core.chinacloudapi.cn;*.core.cloudapi.de;*.core.usgovcloudapi.net;*.storage.azure.net;*.core.sovcloud-api.fr;*.core.sovcloud-api.sg;*.core.sovcloud-api.de'. Any listed here are added to the default. For security, you should only put Microsoft Azure domains here. Separate multiple entries with semi-colons. |



---

**Parent command:** [azcopy](azcopy)

