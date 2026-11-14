# azcopy copy

Copies source data to a destination location

## Synopsis


Copies source data to a destination location. The supported directions and forms of authorization are:
  - local <-> Azure Blob (Microsoft Entra ID or Shared access signature (SAS))
  - local <-> Azure Files SMB (Microsoft Entra ID or Share/directory SAS)
  - local <-> Azure Files NFS (Microsoft Entra ID or Share/directory SAS)
  - local <-> Azure Data Lake Storage (Microsoft Entra ID, SAS, or Shared Key)
  - Azure Blob (Microsoft Entra ID, SAS, public) -> Azure Blob (Microsoft Entra ID or SAS)
  - Data Lake Storage (Microsoft Entra ID or SAS) <-> Data Lake Storage (Microsoft Entra ID or SAS)
  - Data Lake Storage (Microsoft Entra ID or SAS) <-> Azure Blob (Microsoft Entra ID or SAS)
  - Azure Blob (Microsoft Entra ID, SAS or public) -> Azure Files SMB (Microsoft Entra ID or SAS)
  - Azure Files SMB (Microsoft Entra ID or SAS) -> Azure Files SMB (Microsoft Entra ID or SAS)
  - Azure Files SMB (Microsoft Entra ID or SAS) -> Azure Blob (Microsoft Entra ID or SAS)
  - Azure Files NFS (Microsoft Entra ID or SAS) -> Azure Files NFS (Microsoft Entra ID or SAS)
  - AWS S3 (Access Key) -> Azure Block Blob (Microsoft Entra ID or SAS)
  - Google Cloud Storage (Service Account Key) -> Azure Block Blob (Microsoft Entra ID or SAS)

Please refer to the examples for more information.

Advanced:
AzCopy does not support modifications to the source or destination during a transfer. 

When you upload files from a local disk, AzCopy automatically detects the content type of the files based on the file extension or content (if no extension is specified).

The built-in lookup table is small, but on Unix, it is augmented by the local system's mime.types file(s) if those files are available under one or more of these names:

- /etc/mime.types
- /etc/apache2/mime.types
- /etc/apache/mime.types

On Windows, MIME types are extracted from the registry. This feature can be turned off with the help of a flag. Please refer to the flag section.

If you set an environment variable by using the command line, that variable will be readable in your command line history. Consider clearing variables that contain credentials from your command line history.  To keep variables from appearing in your history, you can use a script to prompt the user for their credentials, and to set the environment variable.

## Usage

```bash
azcopy copy [source] [destination]
```

## Examples

```bash
Upload a single file by using Microsoft Entra ID authorization. 
If you have not yet logged into AzCopy, please run the azcopy login command before you run the following command.

  - azcopy cp "/path/to/file.txt" "https://[account].blob.core.windows.net/[container]/[path/to/blob]"

Same as above, but this time also compute MD5 hash of the file content and save it as the blob's Content-MD5 property:

  - azcopy cp "/path/to/file.txt" "https://[account].blob.core.windows.net/[container]/[path/to/blob]" --put-md5

Upload a single file by using a SAS token:

  - azcopy cp "/path/to/file.txt" "https://[account].blob.core.windows.net/[container]/[path/to/blob]?[SAS]"

Upload a single file by using a SAS token and piping (block blobs only):
  
  - cat "/path/to/file.txt" | azcopy cp "https://[account].blob.core.windows.net/[container]/[path/to/blob]?[SAS]" 
	--from-to PipeBlob				

Upload a single file by using piping (block blobs only). 
This example assumes that you've authorized access by using Microsoft Entra ID:

  - cat "/path/to/file.txt" | azcopy cp "https://[account].blob.core.windows.net/[container]/[path/to/blob]" 
	--from-to PipeBlob

Upload an entire directory by using a SAS token:
  
  - azcopy cp "/path/to/dir" "https://[account].blob.core.windows.net/[container]/[path/to/directory]?[SAS]" 
	--recursive=true
or
  - azcopy cp "/path/to/dir" "https://[account].blob.core.windows.net/[container]/[path/to/directory]?[SAS]" 
	--recursive=true --put-md5

Upload a set of files by using a SAS token and wildcard (*) characters:
 
  - azcopy cp "/path/*foo/*bar/*.pdf" "https://[account].blob.core.windows.net/[container]/[path/to/directory]?[SAS]"

Upload files and directories by using a SAS token and wildcard (*) characters:

  - azcopy cp "/path/*foo/*bar*" "https://[account].blob.core.windows.net/[container]/[path/to/directory]?[SAS]" 
	--recursive=true

Upload files and directories to Azure Storage account and set the query-string encoded tags on the blob. 

	- To set tags {key = "bla bla", val = "foo"} and {key = "bla bla 2", val = "bar"}, use the following syntax :
		- azcopy cp "/path/*foo/*bar*" "https://[account].blob.core.windows.net/[container]/[path/to/directory]?[SAS]" 
			--blob-tags="bla%20bla=foo&bla%20bla%202=bar"
	- Keys and values are URL encoded and the key-value pairs are separated by an ampersand('&')
	- https://docs.microsoft.com/en-us/azure/storage/blobs/storage-blob-index-how-to?tabs=azure-portal
	- While setting tags on the blobs, there are additional permissions('t' for tags) in SAS without which the service 
      will give authorization error back.

Download a single file by using Microsoft Entra ID authorization. 
If you have not yet logged into AzCopy, please run the azcopy login command before you run the following command.

  - azcopy cp "https://[account].blob.core.windows.net/[container]/[path/to/blob]" "/path/to/file.txt"

Download a single file by using a SAS token:

  - azcopy cp "https://[account].blob.core.windows.net/[container]/[path/to/blob]?[SAS]" "/path/to/file.txt"

Download a single file by using a SAS token and then piping the output to a file (block blobs only):
  
  - azcopy cp "https://[account].blob.core.windows.net/[container]/[path/to/blob]?[SAS]" 
	--from-to BlobPipe > "/path/to/file.txt"

Download a single file by piping the output to a file (block blobs only). 
This example assumes that you've authorized access by using Microsoft Entra ID
  
  - azcopy cp "https://[account].blob.core.windows.net/[container]/[path/to/blob]" 
	--from-to BlobPipe > "/path/to/file.txt"

Download an entire directory by using a SAS token:
  
  - azcopy cp "https://[account].blob.core.windows.net/[container]/[path/to/directory]?[SAS]" "/path/to/dir" 
	--recursive=true

A note about using a wildcard character (*) in URLs:

There's only two supported ways to use a wildcard character in a URL. 
- You can use one just after the final forward slash (/) of a URL. 
  This copies all of the files in a directory directly to the destination without placing them into a subdirectory. 
- You can also use one in the name of a container as long as the URL refers only to a container and not to a blob. 
  You can use this approach to obtain files from a subset of containers. 

Download the contents of a directory without copying the containing directory itself.
 
  - azcopy cp "https://[srcaccount].blob.core.windows.net/[container]/[path/to/folder]/*?[SAS]" "/path/to/dir"

Download an entire storage account.

  - azcopy cp "https://[srcaccount].blob.core.windows.net/" "/path/to/dir" --recursive

Download a subset of containers within a storage account by using a wildcard symbol (*) in the container name.

  - azcopy cp "https://[srcaccount].blob.core.windows.net/[container*name]" "/path/to/dir" --recursive

Download all the versions of a blob from Azure Storage listed in a text file (i.e, versionidsFile) to local directory. 
Ensure that source is a valid blob, destination is a local folder and versionidsFile is a text file where each version is written on a separate line. 
All the specified versions will get downloaded in the destination folder specified.

  - azcopy cp "https://[srcaccount].blob.core.windows.net/[containername]/[blobname]" "/path/to/dir" 
	--list-of-versions="/another/path/to/dir/[versionidsFile]"

Copy a subset of files within a flat container by using a wildcard symbol (*) in the container name 
without listing all files in the container.

  - azcopy cp "https://[srcaccount].blob.core.windows.net/[containername]/*" "/path/to/dir" --include-pattern="1*"

Copy a single blob to another blob by using a SAS token.

  - azcopy cp "https://[srcaccount].blob.core.windows.net/[container]/[path/to/blob]?[SAS]" 
	"https://[destaccount].blob.core.windows.net/[container]/[path/to/blob]?[SAS]"

Copy a single blob to another blob by using a SAS token on the source URL and Microsoft Entra ID authorization at the destination. 
You have to use a SAS token at the end of the source account URL if you do not have the right permissions to read it with the identity used for login. 

  - azcopy cp "https://[srcaccount].blob.core.windows.net/[container]/[path/to/blob]?[SAS]" 
	"https://[destaccount].blob.core.windows.net/[container]/[path/to/blob]"

Copy one blob virtual directory to another by using a SAS token:

  - azcopy cp "https://[srcaccount].blob.core.windows.net/[container]/[path/to/directory]?[SAS]" 
	"https://[destaccount].blob.core.windows.net/[container]/[path/to/directory]?[SAS]" --recursive=true

Copy all blob containers, directories, and blobs from storage account to another by using a SAS token:

  - azcopy cp "https://[srcaccount].blob.core.windows.net?[SAS]" 
	"https://[destaccount].blob.core.windows.net?[SAS]" --recursive=true

Copy a single object to Blob Storage from AWS S3 by using an access key and a SAS token. 
First, set the environment variable AWS_ACCESS_KEY_ID and AWS_SECRET_ACCESS_KEY for AWS S3 source.
  
  - azcopy cp "https://s3.amazonaws.com/[bucket]/[object]" 
	"https://[destaccount].blob.core.windows.net/[container]/[path/to/blob]?[SAS]"

Copy an entire directory to Blob Storage from AWS S3 by using an access key and a SAS token. 
First, set the environment variable AWS_ACCESS_KEY_ID and AWS_SECRET_ACCESS_KEY for AWS S3 source.
 
  - azcopy cp "https://s3.amazonaws.com/[bucket]/[folder]" 
	"https://[destaccount].blob.core.windows.net/[container]/[path/to/directory]?[SAS]" --recursive=true
    
    Please refer to https://docs.aws.amazon.com/AmazonS3/latest/user-guide/using-folders.html 
	to better understand the [folder] placeholder.

Copy all buckets to Blob Storage from AWS by using an access key and a SAS token. 
First, set the environment variable AWS_ACCESS_KEY_ID and AWS_SECRET_ACCESS_KEY for AWS S3 source.
 
  - azcopy cp "https://s3.amazonaws.com/" "https://[destaccount].blob.core.windows.net?[SAS]" --recursive=true

Copy all buckets to Blob Storage from an AWS region by using an access key and a SAS token. 
First, set the environment variable AWS_ACCESS_KEY_ID and AWS_SECRET_ACCESS_KEY for AWS S3 source.
 
  - azcopy cp "https://s3-[region].amazonaws.com/" "https://[destaccount].blob.core.windows.net?[SAS]" --recursive=true

Copy a subset of buckets by using a wildcard symbol (*) in the bucket name. 
Like the previous examples, you'll need an access key and a SAS token. 
Make sure to set the environment variable AWS_ACCESS_KEY_ID and AWS_SECRET_ACCESS_KEY for AWS S3 source.

  - azcopy cp "https://s3.amazonaws.com/[bucket*name]/" "https://[destaccount].blob.core.windows.net?[SAS]" --recursive=true

Copy blobs from one blob storage to another and preserve the tags from source. 
To preserve tags, use the following syntax:
  	
  - azcopy cp "https://[account].blob.core.windows.net/[source_container]/[path/to/directory]?[SAS]" 
	"https://[account].blob.core.windows.net/[destination_container]/[path/to/directory]?[SAS]" --s2s-preserve-blob-tags=true

Transfer files and directories to Azure Storage account and set the given query-string encoded tags on the blob. 

	- To set tags {key = "bla bla", val = "foo"} and {key = "bla bla 2", val = "bar"}, use the following syntax :
		- azcopy cp "https://[account].blob.core.windows.net/[source_container]/[path/to/directory]?[SAS]" 
          "https://[account].blob.core.windows.net/[destination_container]/[path/to/directory]?[SAS]" --blob-tags="bla%20bla=foo&bla%20bla%202=bar"
	- Keys and values are URL encoded and the key-value pairs are separated by an ampersand('&')
	- https://docs.microsoft.com/en-us/azure/storage/blobs/storage-blob-index-how-to?tabs=azure-portal
  - While setting tags on the blobs, there are additional permissions('t' for tags) in SAS without which the service will give authorization error back.

Copy a single object to Blob Storage from Google Cloud Storage (GCS) by using a service account key and a SAS token. 
First, set the environment variable GOOGLE_APPLICATION_CREDENTIALS for GCS source.
  
  - azcopy cp "https://storage.cloud.google.com/[bucket]/[object]" "https://[destaccount].blob.core.windows.net/[container]/[path/to/blob]?[SAS]"

Copy an entire directory to Blob Storage from GCS by using a service account key and a SAS token. 
First, set the environment variable GOOGLE_APPLICATION_CREDENTIALS for GCS source.
 
  - azcopy cp "https://storage.cloud.google.com/[bucket]/[folder]" 
    "https://[destaccount].blob.core.windows.net/[container]/[path/to/directory]?[SAS]" --recursive=true

Copy an entire bucket to Blob Storage from GCS by using a service account key and a SAS token. 
First, set the environment variable GOOGLE_APPLICATION_CREDENTIALS for GCS source.
 
  - azcopy cp "https://storage.cloud.google.com/[bucket]" "https://[destaccount].blob.core.windows.net/?[SAS]" --recursive=true

Copy all buckets to Blob Storage from GCS by using a service account key and a SAS token. 
First, set the environment variables GOOGLE_APPLICATION_CREDENTIALS and GOOGLE_CLOUD_PROJECT=<project-id> for GCS source
 
  - azcopy cp "https://storage.cloud.google.com/" "https://[destaccount].blob.core.windows.net/?[SAS]" --recursive=true

Copy a subset of buckets by using a wildcard symbol (*) in the bucket name from GCS by using 
a service account key and a SAS token for destination. 
First, set the environment variables GOOGLE_APPLICATION_CREDENTIALS and GOOGLE_CLOUD_PROJECT=<project-id> for GCS source
 
  - azcopy cp "https://storage.cloud.google.com/[bucket*name]/" "https://[destaccount].blob.core.windows.net/?[SAS]" --recursive=true

To copy files changed before or after the AzCopy job has started, AzCopy provides date/time in the job log in ISO8601 format 
(search for 'ISO 8601 START TIME' in the job log) that can be used with the --include-after and --include-before flags, see examples below. 
This is helpful for incremental copies.

Copy a subset of files modified on or after the given date/time (in ISO8601 format) in 
a container by using the include-after flag.

  - azcopy cp "https://[srcaccount].blob.core.windows.net/[containername]?[SAS]" 
	"https://[dstaccount].blob.core.windows.net/[containername]?[SAS]" --include-after='2020-08-19T15:04:00Z''"

Copy a subset of files modified on or before the given date/time (in ISO8601 format) in a container by using the include-before flag.

  - azcopy cp "https://[srcaccount].blob.core.windows.net/[containername]?[SAS]" 
	"https://[dstaccount].blob.core.windows.net/[containername]?[SAS]" --include-before='2020-08-19T15:04:00Z'"

```


## Options

| Flag | Type | Default | Description |
|------|------|---------|-------------|
| `--as-subdir` | bool | `true` | True by default. Places folder sources as subdirectories under the destination. |
| `--backup` | bool | `false` | False by default. Activates Windows' SeBackupPrivilege for uploads, or SeRestorePrivilege for downloads,to allow AzCopy to see read all files, regardless of their file system permissions, and to restore allpermissions. Requires that the account running AzCopy already has these permissions(e.g. has Administrator rights or is a member of the 'Backup Operators' group). All this flag does is activate privileges that the account already has. |
| `--blob-tags` | string | `` | Set tags on blobs to categorize data in your storage account. Multiple blob tags should be separated by '&', i.e. 'foo=bar&some=thing'. |
| `--blob-type` | string | `Detect` | Defines the type of blob at the destination. This is used for uploading blobs and when copying between accounts (default 'Detect'). Valid values include 'Detect', 'BlockBlob', 'PageBlob', and AppendBlob. When copying between accounts, a value of 'Detect' causes AzCopy to use the type of sourceblob to determine the type of the destination blob. When uploading a file, 'Detect' determines if thefile is a VHD or a VHDX file based on the file extension. If the file is either a VHD or VHDX file, AzCopy treats the file as a page blob. |
| `--block-blob-tier` | string | `None` | Upload block blob to Azure Storage using this blob tier. (default 'None'). Valid options are Hot, Cold, Cool, Archive |
| `--block-size-mb` | float64 | `0` | Use this block size (specified in MiB) when uploading to Azure Storage, and downloading from Azure Storage. The default value is automatically calculated based on file size. Decimal fractions are allowed (For example: 0.25). When uploading or downloading, maximum allowed block size is 0.75 * AZCOPY_BUFFER_GB. Please refer https://learn.microsoft.com/en-us/azure/storage/common/storage-use-azcopy-optimize#optimize-memory-use. |
| `--cache-control` | string | `` | Set the cache-control header. Returned on download. |
| `--check-length` | bool | `true` | True by default. Check the length of a file on the destination after the transfer. If there is a mismatch between source and destination, the transfer is marked as failed. |
| `--check-md5` | string | `FailIfDifferent` | Specifies how strictly MD5 hashes should be validated when downloading. Only available when downloading. Available options: NoCheck, LogOnly, FailIfDifferent, FailIfDifferentOrMissing (default 'FailIfDifferent'). |
| `--content-disposition` | string | `` | Set the content-disposition header. Returned on download. |
| `--content-encoding` | string | `` | Set the content-encoding header. Returned on download. |
| `--content-language` | string | `` | Set the content-language header. Returned on download. |
| `--content-type` | string | `` | Specifies the content type of the file. Implies no-guess-mime-type flag is set to true. Returned on download. |
| `--cpk-by-name` | string | `` | Client provided key by name lets clients making requests against Azure Blob storage an option to provide an encryption key on a per-request basis. Provided key name will be fetched from Azure Key Vault and will be used to encrypt the data. |
| `--cpk-by-value` | bool | `false` | False by default. Client provided key by name lets clients making requests against Azure Blob storage an option to provide an encryption key on a per-request basis. Provided key and its hash will be fetched from environment variables(CPK_ENCRYPTION_KEY and CPK_ENCRYPTION_KEY_SHA256 must be set). |
| `--decompress` | bool | `false` | False by default. Automatically decompress files when downloading, if their content-encoding indicatesthat they are compressed. The supported content-encoding values are 'gzip' and 'deflate'. File extensions of '.gz'/'.gzip' or '.zz' aren't necessary, but will be removed if present. |
| `--disable-auto-decoding` | bool | `false` | False by default to enable automatic decoding of illegal chars on Windows. Can be set to true to disable automatic decoding. |
| `--dry-run` | bool | `false` | False by default. Prints the file paths that would be copied by this command. This flag does not copy the actual files. The --overwrite flag has no effect. If you set the --overwrite flag to false, files in the source directory are listed even if those files exist in the destination directory. |
| `--exclude-attributes` | string | `` | (Windows only) Exclude files whose attributes match the attribute list. For example: A;S;R |
| `--exclude-blob-type` | string | `` | Optionally specifies the type of blob (BlockBlob/ PageBlob/ AppendBlob) to exclude when copying blobs from the container or the account. Use of this flag is not applicable for copying data from non azure-service to service. More than one blob should be separated by ';'. |
| `--exclude-container` | string | `` | Exclude these containers when transferring from Account to Account only. Multiple containers can be separated with ';', i.e. 'containername;containernametwo'. |
| `--exclude-path` | string | `` | Exclude these paths when copying. This option does not support wildcard characters (*). Checks relative path prefix (For example: myFolder;myFolder/subDirName/file.pdf). When used in combination with account traversal, paths do not include the container name. |
| `--exclude-pattern` | string | `` | Exclude these files when copying. This option supports wildcard characters (*). Separate files by using a ';' (For example: *.jpg;*.pdf;exactName). |
| `--exclude-regex` | string | `` | Exclude all the relative path of the files that align with regular expressions. Separate regular expressions with ';'. |
| `--follow-symlinks` | bool | `false` | False by default. Follow symbolic links when uploading from local file system. If neither --follow-symlinks nor --preserve-symlinks is set, symlinks are skipped. |
| `--force-if-read-only` | bool | `false` | False by default. When overwriting an existing file on Windows or Azure Files, force the overwriteto work even if the existing file has its read-only attribute set |
| `--from-to` | string | `` | Specified to nudge AzCopy when resource detection may not work (e.g. piping/emulator/azure stack); Valid FromTo are pairs of Source-Destination words (e.g. BlobLocal, BlobBlob) that specify the source and destination resource types. All valid FromTos are: BlobBlob, BlobBlobFS, BlobFSBlob, BlobFSBlobFS, BlobFSFile, BlobFSFile, BlobFSLocal, BlobFile, BlobFile, BlobLocal, BlobPipe, FileBlob, FileBlobFS, FileSMBFileSMB, FileSMBLocal, FileNFSFileNFS, FileNFSFileSMB, FileNFSLocal, FilePipe, FileBlob, FileBlobFS, FileSMBFileNFS, FileSMBFileSMB, FileSMBLocal, FilePipe, GCPBlob, LocalBlob, LocalBlobFS, LocalFileSMB, LocalFileNFS, LocalFileSMB, PipeBlob, PipeFile, PipeFile, S3Blob |
| `--hardlinks` | string | `follow` | Specifies how hardlinks should be handled. This flag is only applicable when downloading from an Azure NFS file share, uploading to an Azure Files NFS share, or performing service-to-service copies involving Azure Files NFS. The supported options are 'follow' (default), 'skip' and 'preserve'. 'follow' means that the hardlinked files are transferred as separate files. 'skip' means that all the hardlinked files are skipped. 'preserve' means that hardlink relationships are maintained at the destination where supported. Note: When using 'preserve', the source and destination must be on a file system that supports hardlinks. Behavior may differ based on the transfer direction. For uploads or service-to-service transfers (Azure Files NFS as destination), out-of-scope hardlinks are preserved since file updates occur in place. For downloads (local filesystem as destination), out-of-scope hardlinks may be broken due to the default temp-file and rename behavior. |
| `--include-after` | string | `` | Include only those files modified on or after the given date/time. The value should be in ISO8601 format. If no timezone is specified, the value is assumed to be in the local timezone of the machine running AzCopy. E.g. '2020-08-19T15:04:00Z' for a UTC time, or '2020-08-19' for midnight (00:00) in the local timezone. As of AzCopy 10.5, this flag applies only to files, not folders, so folder properties won't be copied when using this flag with --preserve-info or --preserve-permissions. |
| `--include-attributes` | string | `` | (Windows only) Include files whose attributes match the attribute list. For example: A;S;R |
| `--include-before` | string | `` | Include only those files were modified before or on the given date/time. The value should be in ISO8601 format. If no timezone is specified, the value is assumed to be in the local timezone of the machine running AzCopy. E.g. '2020-08-19T15:04:00Z' for a UTC time, or '2020-08-19' for midnight (00:00) in the local timezone. As of AzCopy 10.7, this flag applies only to files, not folders,so folder properties won't be copied when using this flag with --preserve-info or --preserve-permissions. |
| `--include-directory-stub` | bool | `false` | False by default to ignore directory stubs. Directory stubs are blobs with metadata 'hdi_isfolder:true'. Setting value to true will preserve directory stubs during transfers.Including this flag with no value defaults to true (e.g, azcopy copy --include-directory-stubis the same as azcopy copy --include-directory-stub=true). |
| `--include-path` | string | `` | Include only these paths when copying. This option does not support wildcard characters (*). Checks the relative path prefix (For example: myFolder;myFolder/subDirName/file.pdf). |
| `--include-pattern` | string | `` | Include only these files when copying. This option supports wildcard characters (*). Separate files by using a ';' (For example: *.jpg;*.pdf;exactName). |
| `--include-regex` | string | `` | Include only the relative path of the files that align with regular expressions. Separate regular expressions with ';'. |
| `--list-of-versions` | string | `` | Specifies a path to a text file where each version id is listed on a separate line. Ensure that the source must point to a single blob and all the version ids specified in thefile using this flag must belong to the source blob only. AzCopy will download the specified versions in the destination folder provided. |
| `--metadata` | string | `` | Upload to Azure Storage with these key-value pairs as metadata. Multiple key-value pairs should be separated by ';', i.e. 'foo=bar;some=thing' |
| `--no-guess-mime-type` | bool | `false` | False by default. Prevents AzCopy from detecting the content-type based on the extension or content of the file. |
| `--overwrite` | string | `true` | Overwrite the conflicting files and blobs at the destination if this flag is set to true (default 'true'). Possible values include 'true', 'false', 'prompt', and 'ifSourceNewer'. For destinations that support folders, conflicting folder-level propertieswill be overwritten if this flag is 'true' or if a positive response is provided to the prompt. |
| `--page-blob-tier` | string | `None` | Upload page blob to Azure Storage using this blob tier. (default 'None'). Valid options are P10, P15, P20, P30, P4, P40, P50, P6 |
| `--posix-properties-style` | string | `Standard` | Accepted values: `standard` (default) and `amlfs`. Use this flag to specify the style of POSIX properties to preserve. `amlfs` will preserve POSIX property metadata compatible with Azure Managed Lustre File System. This flag must be used in-tandem with --preserve-posix-properties. |
| `--preserve-info` | bool | `false` | Specify this flag if you want to preserve properties during the transfer operation.The previously available flag for SMB (--preserve-smb-info) is now redirected to --preserve-info flagfor both SMB and NFS operations. The default value is true for Windows when copying to Azure Files SMBshare and for Linux when copying to Azure Files NFS share. |
| `--preserve-last-modified-time` | bool | `false` | False by default. Preserves Last Modified Time. Only available when destination is file system. |
| `--preserve-owner` | bool | `true` | Only has an effect in downloads, and only when --preserve-smb-permissions is used. If true (the default), the file Owner and Group are preserved in downloads. If set to false, --preserve-smb-permissions will still preserve ACLs but Owner and Group will be based on the user running AzCopy |
| `--preserve-permissions` | bool | `false` | False by default. Preserves ACLs between aware resources (Windows and Azure Files SMB, or Data Lake Storage to Data Lake Storage) and permissions between aware resources(Linux to Azure Files NFS). For accounts that have a hierarchical namespace, your security principal must be the owning user of the target container or it must be assigned the Storage Blob Data Owner role, scoped to the targetcontainer, storage account, parent resource group, or subscription. For downloads, you will also need the --backup flag to restore permissions where the new Owner will not be the user running AzCopy. This flag applies to both files and folders, unless a file-only filter is specified (e.g. include-pattern). |
| `--preserve-posix-properties` | bool | `false` | False by default. 'Preserves' property info gleaned from stat or statx into object metadata. |
| `--preserve-symlinks` | bool | `false` | Preserve symbolic links when performing copy operations involving NFS resources or blob storages. If enabled, the symlink destination is stored as the blob content instead of uploading the file or folder it points to. This flag is applicable when either the source or destination is an NFS file share. Note: Not supported for Azure Files SMB shares, as symlinks are not supported in those services. |
| `--put-blob-size-mb` | float64 | `0` | Use this size (specified in MiB) as a threshold to determine whether to upload a blob as a single PUT request when uploading to Azure Storage. The default value is automatically calculated based on file size. Decimal fractions are allowed (For example: 0.25). |
| `--put-md5` | bool | `false` | Create an MD5 hash of each file, and save the hash as the Content-MD5 property of the destinationblob or file. By default the hash is NOT created. Only available when uploading. |
| `--recursive` | bool | `false` | False by default. Look into sub-directories recursively when uploading from local file system. |
| `--s2s-detect-source-changed` | bool | `false` | False by default. Detect if the source file/blob changes while it is being read. This parameter only applies to service to service copies, because the corresponding checkis permanently enabled for uploads and downloads. |
| `--s2s-handle-invalid-metadata` | string | `ExcludeIfInvalid` | Specifies how invalid metadata keys are handled. Available options: ExcludeIfInvalid, FailIfInvalid, RenameIfInvalid (default 'ExcludeIfInvalid'). |
| `--s2s-preserve-access-tier` | bool | `true` | Preserve access tier during service to service copy. Please refer to [Azure Blob storage: hot, cool, cold, and archive access tiers](https://docs.microsoft.com/azure/storage/blobs/storage-blob-storage-tiers) to ensure destination storage account supports setting access tier. In the cases that setting access tier is not supported, please use s2sPreserveAccessTier=falseto bypass copying access tier. (default true). |
| `--s2s-preserve-blob-tags` | bool | `false` | False by default. Preserve blob tags during service to service transfer from one blob storage to another. |
| `--s2s-preserve-properties` | bool | `true` | Preserve full properties during service to service copy. For AWS S3 and Azure File non-single file source, the list operation doesn't return full properties of objects and files. To preserve full properties, AzCopy needs to send one additionalrequest per object or file. (default true) |
| `--trailing-dot` | string | `` | Available options: Enable, Disable, AllowToUnsafeDestination. 'Enable'(Default) treats trailing dot file operations in a safe manner between systems that support these files. On Windows, the transfers will not occur to stop risk of data corruption. See 'AllowToUnsafeDestination' to bypass this. 'Disable' reverts to the legacy functionality, where trailing dot files are ignored. This can result in potential data corruption if the transfer contains two paths that differ only by a trailing dot (E.g 'path/foo' and 'path/foo.'). If this flag is set to 'Disable' and AzCopy encounters a trailing dot file, it will warn customers in the scanning log but will not attempt to abort the operation. If the destination does not support trailing dot files (Windows or Blob Storage), AzCopy will fail if the trailing dot file is the root of the transfer and skip any trailing dot pathsencountered during enumeration. 'AllowToUnsafeDestination' supports transferring trailing dot files to systems that do not support them e.g Windows. Use with caution acknowledging risk of data corruption, when two fileswith different contents 'path/bar' and 'path/bar.' (differ only by a trailing dot) are seen asidentical. |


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

