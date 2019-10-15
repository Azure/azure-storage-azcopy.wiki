- AzCopy v10 by default uses 8MB block sizes. Your files are uploaded to the service in 8MB chunks.
- The block size is configurable through the block-size flag, and can be increased up to 100MB.

**Ingress**
- If you have 1TB data, it will cost AzCopy at least 131,072 REST API requests using 8MB blocks. Note that network failures, or throttling errors may trigger retries for the REST requests but will likely be negligible overall.
- Based on the pricing info [here](https://azure.microsoft.com/en-us/pricing/details/storage/blobs/), for an LRS Hot account in West US 2 the ingress will cost 65 cents.
 
**Egress**
- In addition to the above, for egress AzCopy will need to enumerate blobs using List Blobs calls. 10,000 List Blobs calls cost only 5 cents. Each List Blob call returns up to 5000 blob items in the list.
- Performing service-to-service transfers counts towards egress on the source storage account. Based upon the bandwidth pricing details [here](https://azure.microsoft.com/en-ca/pricing/details/bandwidth/), within the first 10 TB (but past the first free 5GB) of egress each month, You'll be paying $0.112 per GB transferred out of the source storage account.
     - Note that S2S transfers within the same region do not count towards egress.