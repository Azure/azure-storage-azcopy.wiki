**MD5 Hashes**

AzCopyV10 supports MD5 hashes to validate the integrity of file contents.  To opt in to this mechanism, include `--put-md5` on the command line when uploading to Azure.  NOTE that the actual check does not happen until the uploaded blob is used (i.e. downloaded) by AzCopy or another MD5-aware tool. 

The overall process looks like this:

1. At upload time, the hash of the original disk file is computed, and recorded against the blob. I.e. hash of source file is stored against blob.
2. At download time, when the file is written to disk, a new hash is computed. This new "download time" hash is compared to the original hash from the time of upload.  If they match, that proves that the downloaded file, as written to disk, exactly matches the original file as read at the time of upload.  By default, AzCopy will signal a failure if they don't match. This behavior can be configured by the `--check-md5` flag.  The default is to check hashes for all blobs that have them, but to do no check on blobs that have no hash.

**HTTPS**

For security, we recommend the use of HTTPS, rather than HTTP, for all use of AzCopy.  HTTPS is a tamper-resistant protocol, to protect against entities on the network deliberately changing data.  Because it is tamper-resistant, it also  provides protection against accidental network-level errors.
