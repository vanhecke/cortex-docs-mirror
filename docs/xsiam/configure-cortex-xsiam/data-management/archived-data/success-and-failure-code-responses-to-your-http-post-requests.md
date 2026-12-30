# Success and failure code responses to your HTTP POST requests

Path: Cortex XSIAM Documentation > Configure Cortex XSIAM > Data management > Archived data > Success and failure code responses to your HTTP POST requests
Source: https://cortex-docs.paloaltonetworks.com/cortex-xsiam/configure-cortex-xsiam/data-management/archived-data/success-and-failure-code-responses-to-your-http-post-requests
Products: cortex-xsiam, data-retention
Summary: Interpret HTTP POST responses when importing Cortex XSIAM archived data.
The following table provides the various success and failure code responses to your HTTP POST requests, which can help you troubleshoot any problems with your HTTP collector configuration.

- 200: Success code that indicates there are no errors and the request was successful. The `last_used` field timestamp is updated accordingly. — `{ "ok": "true"}`
- 400: The partition date value (`x-cortex-partition`) is missing or empty in the HTTP request.
- 400: The partition date value in the HTTP request (`x-cortex-partition`) isn't in the correct format of `YYYY-MM-DD`.
- 400: Dataset name value (x-cortex-source-dataset) is missing or empty in the HTTP request.
- 401: Unauthorized error code that indicates an incorrect authorization key for the HTTP collector is being used. — `{ "error": "Failed to validate authentication detail"}`
- 403: Wrong header key for the HTTP collector is in the HTTP request and cannot be used.
- 403: Partition date value (x-cortex-partition) in the HTTP request is not within the license retention period for hot and cold storage.
- 413: Error code indicating the request entity is too large as the request size is more than the 25 MB limit. — `Request entity too large as the size is more than 25 MB limit`
- 429: Daily ingestion limit of <number> files is exceeded.</number>
- 429: Daily file size ingestion limit of <number> GB is exceeded.</number>
- 500: Error code indicating an unexpected internal error while processing the bulk load HTTP request. — `Unexpected error while processing bulk load request`
