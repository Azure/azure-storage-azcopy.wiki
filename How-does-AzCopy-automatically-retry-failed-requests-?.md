To provide resiliency to network level issues, as well as Storage service throttling errors (HTTP status code 500s), AzCopy retries a failed request (e.g. uploading of a single chunk of 8MB) 20 times with exponential backoff with a maximum wait of 1 minute between each retry. AzCopy stops retrying timing out the overall operation after 15 minutes to eliminate long duration of retries.

Here is an example request failure:

* Imagine the first HTTP PUT request takes 10 seconds
* 1 retry would happen in 0 seconds, and may take 1 second (may take up 15 mins)
* 2nd retry: 1 seconds + 1 second
* 3rd retry: 2 seconds + 1 second
* 4th retry: 4 seconds + 1 second
* 5th retry: 8 seconds + 1 second
* 6th retry: 16 seconds + 1 second
* 7th retry: 32 seconds + 1 second
* 8th retry: 1 minute + 1 seconds
* 9th retry: 1 minute + 1 seconds
* 10th retry: 1 minute + 1 seconds
* 11th retry: 1 minute + 1 seconds
* ....


 