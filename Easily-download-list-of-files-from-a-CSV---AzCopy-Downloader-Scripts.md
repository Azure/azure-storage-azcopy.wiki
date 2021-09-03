# AzCopy Downloader Scripts

The scripts detailed in this document can be used to download the files listed in the CSV file provided by Microsoft. The scripts rely on several dependencies, including AzCopy v10.

- [CSV format](#csv-format)
- [Download instructions](#download-instructions)
- [Windows PowerShell Script](#windows-powershell-script)
  - [PowerShell Script](#powershell-script)
- [Linux Bash Script](#linux-bash-script)
  - [Bash Script](#bash-script)

## CSV format

| AccountName | PartitionKey |
| --- | --- |
| mystorageaccount | /container1/myfile1.txt |
| mystorageaccount | /container2/myfile2.txt |
| mystorageaccount | /container3/myfile3.txt |

## Download instructions

1. First, download the AzCopy V10 executable file to any directory on your computer. AzCopy V10 is just an executable file, so there's nothing to install.

   - [Windows 64-bit](https://aka.ms/downloadazcopy-v10-windows) (zip)
   - [Windows 32-bit](https://aka.ms/downloadazcopy-v10-windows-32bit) (zip)
   - [Linux x86-64](https://aka.ms/downloadazcopy-v10-linux) (tar)

   These files are compressed as a zip file (Windows) or a tar file (Linux). To download and decompress the tar file on Linux, see the documentation for your Linux distribution.

1. Once AzCopy has been extracted, copy the CSV file your were provided to the same directory as the AzCopy executable.

1. Next, determine what type of authorization credential you will use with AzCopy. You can provide authorization credentials by using Azure Active Directory (AD), or by using a Shared Access Signature (SAS) token.

    Use this table as a guide:

    | Storage type | Currently supported method of authorization |
    | --- | --- |
    | Blob storage | Azure AD & SAS |
    | Blob storage (hierarchical namespace) | Azure AD & SAS |
    | File storage | SAS only |

    - To authorize access by using Azure AD, see [Authorize access to blobs with AzCopy and Azure Active Directory (Azure AD)](https://docs.microsoft.com/azure/storage/common/storage-use-azcopy-authorize-azure-active-directory).
    - To learn more about SAS tokens and how to obtain one, see [Using shared access signatures (SAS)](https://docs.microsoft.com/azure/storage/common/storage-sas-overview).

1. From the directory that contains both your CSV file and AzCopy, execute one of the provided scripts for Windows or Linux.

## Windows PowerShell Script

1. Save this script with the name `AzScrubberDownloader.ps1` to the same directory that contains your CSV file and AzCopy.

2. If you are using a SAS token for authorization, set the `$sasToken` variable in the script to the value of the token you obtained earlier.

    > **Note:** If you are using Azure AD for authorization, this variable does not need to be set. Uncomment the line `.\azcopy.exe login`.

3. Execute the script:

    ```powershell
    .\AzScrubberDownloader.ps1
    ```

### PowerShell Script

```powershell
# Uncomment this line if you are using Azure AD authorization

#.\azcopy.exe login

# Set the following variable to your SAS token. If you are using Azure AD for authorization, this variable does not need to be set.

$sasToken = ""
$blobEndpoint = ".blob.core.windows.net"

$invocation = (Get-Variable MyInvocation).Value
$directoryPath = Split-Path $invocation.MyCommand.Path  

$directoryPathForDownload= $directoryPath + "\" +"Downloads"
if(!(Test-Path -path $directoryPathForDownload)) {  
    New-Item -ItemType directory -Path $directoryPathForDownload
    Write-Host "Folder path has been created successfully at: $($directoryPathForDownload)" -ForegroundColor Green
} else { 
    Write-Host "The folder path $($directoryPathForDownload) already exists" -ForegroundColor Yellow
}

$csv = Import-Csv -Path .\ScrubberOutput.csv

Write-Host "Downloading $($csv.Length) objects..." -ForegroundColor Green

foreach ($object in $csv) {
    $objectUrl = [string]::Format("https://{0}{1}{2}{3}",$object.AccountName,$blobEndpoint,$object.PartitionKey,$sasToken)

    Write-Host "`tDownloading $($objectUrl)" -ForegroundColor Yellow

    $partitionKey = $object.PartitionKey
    $partitionPath = $partitionKey.Substring(0, $partitionKey.LastIndexOf("/")) -replace "/", "\"

    $directoryPathForDownloadTemp=$directoryPathForDownload+$partitionPath
    if(!(Test-Path -path $directoryPathForDownloadTemp)) {  
        New-Item -ItemType directory -Path $directoryPathForDownloadTemp
        Write-Host "`tFolder path has been created successfully at: $($directoryPathForDownloadTemp)" -ForegroundColor Green
    } else { 
        Write-Host "`tThe folder path $($directoryPathForDownloadTemp) already exists" -ForegroundColor Yellow
    }

    $downloadPath =  [string]::Format("{0}{1}",$directoryPathForDownload,$object.PartitionKey) -replace "/", "\"
    
    .\azcopy.exe copy "$objectUrl" "$downloadPath" --recursive --from-to=BlobLocal
}

Write-Host "Download complete!" -ForegroundColor Green
```

## Linux Bash Script

1. Save this script with the name `AzScrubberDownloader.sh` to the same directory that contains your CSV file and AzCopy.

2. If you are using a SAS token for authorization, set the `$sasToken` variable in the script to the value of the token you obtained earlier.

    > **Note:** If you are using Azure AD for authorization, this variable does not need to be set. Uncomment the line `.\azcopy.exe login`.

3. Execute the script:

    ```powershell
    .\AzScrubberDownloader.ps1
    ```

### Bash Script

```sh
#!/bin/bash

# Uncomment this line if you are using Azure AD authorization

#.\azcopy login

# Set the following variable to your SAS token. If you are using Azure AD for authorization, this variable does not need to be set.

sasToken=""
blobEndpoint=".blob.core.windows.net"

directoryPath=$(pwd)

directoryPathForDownload="$directoryPath/Downloads"

if [[ ! -e $directoryPathForDownload ]]; then
    mkdir -p $directoryPathForDownload
    echo "Folder path has been created successfully at: $directoryPathForDownload"
elif [[ -e $directoryPathForDownload ]]; then
    echo "The folder path $directoryPathForDownload already exists" 1>&2
fi

echo "Downloading objects..."

{
    read
    while IFS=, read -r acctName partKey; do
        objectUrlBase="https://$acctName$blobEndpoint$partKey"
        objectUrlBase=${objectUrlBase//$'\r'}
        objectUrl="$objectUrlBase$sasToken"
    
        echo "Downloading $objectUrl"

        partitionPath=$(dirname $partKey)
        directoryPathForDownloadTemp="${directoryPathForDownload}${partitionPath}"

        if [[ ! -e $directoryPathForDownloadTemp ]]; then
            mkdir -p $directoryPathForDownloadTemp
            echo "Folder path has been created successfully at: $directoryPathForDownloadTemp"
        elif [[ -e $directoryPathForDownloadTemp ]]; then
            echo "The folder path $directoryPathForDownloadTemp already exists" 1>&2
        fi

        downloadPath="${directoryPathForDownload}${partKey}"
        downloadPath=${downloadPath//$'\r'}

        # force an empty stdin to azcopy - https://github.com/Azure/azure-storage-azcopy/issues/974
        : | ./azcopy copy "$objectUrl" "$downloadPath" --recursive --from-to=BlobLocal
    done 
} < "$directoryPath/ScrubberOutput.csv"

echo "Download complete!"
```
