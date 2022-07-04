# AzCopy Set Properties 

AzCopy supports setting properties on the given location (Blob, File, ADLS Gen2) from release 10.16.0 onwards.

At present, we support setting following properties :- 
## Changing tier on blob

### To change tier of a block blob 
```golang
azcopy setprops "https://[account].blob.core.windows.net/[container]/[path/to/blob]" --block-blob-tier=[Hot/Cool/Archive]--rehydrate-priority=[Standard/High]
```

### To change tier of a page blob

```golang
azcopy setprops "https://[account].blob.core.windows.net/[container]/[path/to/blob]" --page-blob-tier=[P10/P15/P20/P30/P4/P40/P50/P6]--rehydrate-priority=[Standard/High]
```

### To recursively change tier of all the blobs in a directory
  
```golang
azcopy setprops "https://[account].blob.core.windows.net/[container]/[path/to/directory]" --recursive --block-blob-tier=[Hot/Cool/Archive]--rehydrate-priority=[Standard/High]
```

Note: 
* A blob in the Archive tier is offline — that is, it cannot be read or modified — until it is rehydrated. The rehydration process can take several hours and has associated costs. Please read the public documentation before proceeding.
* The default rehydration priority is set to STANDARD.
* If you are using DFS endpoint, it will be replaced by equivalent blob endpoints.

To learn more, refer to the public documentations here :-
* [Overview of Blob access tiers](https://docs.microsoft.com/en-us/azure/storage/blobs/access-tiers-overview)
* [Set a blob's access tier](https://docs.microsoft.com/en-us/azure/storage/blobs/access-tiers-online-manage)
* [Archive a blob](https://docs.microsoft.com/en-us/azure/storage/blobs/archive-blob), [Blob rehydration from the Archive tier](https://docs.microsoft.com/en-us/rest/api/storageservices/set-blob-tier)
* [Rehydrate an archived blob to an online tier](https://docs.microsoft.com/en-us/azure/storage/blobs/archive-rehydrate-to-online-tier)

## Changing [Blob Index Tags](https://docs.microsoft.com/en-us/azure/storage/blobs/storage-manage-find-blobs?tabs=azure-portal)

### To Change blob-index-tags of a blob to `{key = "abc", val = "def"}` and `{key = "ghi", val = "jkl"}` 

```golang
azcopy setprops "https://[account].blob.core.windows.net/[container]/[path/to/blob]" --blob-tags=abc=def&ghi=jkl
```

### To recursively change blob-index-tags of all the blobs in a directory, use `--recursive` flag.
  
```golang
azcopy setprops "https://[account].blob.core.windows.net/[container]/[path/to/directory]" --recursive --blob-tags=abc=def&ghi=jkl
```

## Removing [Blob Index Tags](https://docs.microsoft.com/en-us/azure/storage/blobs/storage-manage-find-blobs?tabs=azure-portal)

### To remove/clear existing blob-index-tags from blob 

```golang
azcopy setprops "https://[account].blob.core.windows.net/[container]/[path/to/blob]" --blob-tags=clear
```

### To recursively remove/clear existing blob-index-tags from all the blobs in a directory
  
```golang
azcopy setprops "https://[account].blob.core.windows.net/[container]/[path/to/directory]" --recursive --blob-tags=clear
```

Note:
* Blob tags are a property of blobs only. So when setting blob tags, location must always be Blob / ADLS Gen2.
* If you are using DFS endpoint, it will be replaced by equivalent blob endpoints.
* Keys and values are URL encoded and the key-value pairs are separated by an ampersand('&')
* Setting blob index tags can be performed by the [Storage Blob Data Owner](https://docs.microsoft.com/en-us/azure/role-based-access-control/built-in-roles#storage-blob-data-owner) and by anyone with a Shared Access Signature that has permission to access the blob's tags ([the t SAS permission](https://docs.microsoft.com/en-us/rest/api/storageservices/set-blob-tags#authorization)).
* In addition, RBAC users with the Microsoft.Storage/storageAccounts/blobServices/containers/blobs/tags/write permission can perform this operation.
* Caution: **AzCopy does not append blob-tags to existing blob-tags. The default behaviour is to clear the existing blob-tags and apply the provided blob-tags.** 

## Changing Metadata 

### To change the metadata of blob to `{key = "abc", val = "def"}` and `{key = "ghi", val = "jkl"}`

```golang
azcopy setprops "https://[account].blob.core.windows.net/[container]/[path/to/blob]" --metadata=abc=def;ghi=jkl
```

### To recursively change the metadata of all files in a directory to {key = "abc", val = "def"} and {key = "ghi", val = "jkl"}

```golang
azcopy setprops "https://[account].blob.core.windows.net/[container]/[path/to/virtual/dir]" --recursive --metadata=abc=def;ghi=jkl
```

## Removing Metadata 

### To remove/clear all existing metadata from blob

```golang
azcopy setprops "https://[account].blob.core.windows.net/[container]/[path/to/blob]" --metadata=clear
```

### To recursively remove/clear all existing metadata from all files in a directory 

```golang
azcopy setprops "https://[account].blob.core.windows.net/[container]/[path/to/blob]" --recursive --metadata=clear
```

Note:
* Metadata follows [C# based naming convention](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/). 
* [Setting and retrieving properties and metadata for Blob service resources](https://docs.microsoft.com/en-us/rest/api/storageservices/setting-and-retrieving-properties-and-metadata-for-blob-resources)
* Caution: **AzCopy does not append metadata to existing metadata. The default behaviour is to clear the existing metadata and apply the given metadata.**



