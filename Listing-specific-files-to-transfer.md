You can create a list of specific files to transfer, and then tell AzCopy to transfer only those exact files. As of version 10.1.2, this flag remains undocumented (except for this wiki page) and it does not appear in the in-app command line help. It is however regularly used by Azure Storage Explorer to pass file lists to its embedded copy of AzCopy.


NOTE: versions up to 10.2.1 use the JSON format that is documented below. In future versions, it will change to a simple list (not JSON) with one file per line.

To use this feature, create a JSON file that lists the files to be transferred, which are all under the root source directory. The format of the JSON file should look like this:

```
{
   "Files":[
      "File_1.pdf",
      "subdirA/File_2.pdf"
   ]
}
```
(For subdirectories, the second file in the example above, you can use / for all platforms, even Windows).

Then, invoke AzCopy like this for uploads:
```
AzCopy copy d:\sourceDir "http://urlToDestination" --list-of-files fullPathToYourJsonFile
```
And it will transfer the files `d:\sourceDir\File_1.pdf` and `d:\sourceDir\subdirA\File_2.pdf`

For downloads, the process is similar - the names in the JSON file are appended to the source container/virtual directory to produce the full URLs of the files to download.

