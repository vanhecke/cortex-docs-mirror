# Indicator Rules
Applies to: XDR
src: xdr-api/cortex-platform/indicator-rules

APIs for managing indicator rules

## Insert Simple Indicators, CSV

> Upload IOCs in CSV format that you retrieved from external threat intelligence sources. \
> \
> Note: Cortex XDR does not scan historic data, but rather only new incoming data.\
> \
> \*\*Required license:\*\* Cortex XDR.

Server: `https://api-yourfqdn`

Tag `Indicator rules`

**POST** `/public_api/v1/indicators/insert_csv` (postInsertCsv)
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Request body (application/json):
- `request_data` (string, required): The body of this request contains a JSON object with a single field: `request_data`. This field is required. Its value is as string containing two or more comma-separated lines. The first line must contain the CSV header. All subsequent lines must represent IOC data. Each line must include at a minimum the required CSV fields, which are identified below. To help you validate the upload, you can send a separate validate field to view an array of errors with an unsuccessful call. For the complete list of supported fields, see [Insert CSV Fields](https://app.gitbook.com/s/FK89utN7l3ilSek2DmU5/cortex-platform/cortex-platform-papi-tables#insert-csv-fields).
- `validate` (boolean): Indicates whether to return an array of errors in the case of an unsuccessful update indicator API request.
Responses:
- 200: SUCCESS
  - `reply` (object)
    - `success` (boolean): true=upload successful
    - `validation_errors` (array of object): Array of the following fields: - indicator: Name of the indicator that failed to upload. - error: Description of the error that caused the indicator to upload.
      - `error` (string)
      - `indicator` (string)
- 400: Bad Request. Got an invalid JSON.
  - `reply`
- 401: Unauthorized access. An issue occurred during authentication. This can indicate an incorrect key, id, or other invalid authentication parameters.
  - `reply`
- 402: Unauthorized access. User does not have the required license type to run this API.
  - `reply`
- 403: Forbidden access. The provided API Key does not have the required RBAC permissions to run this API.
  - `reply`
- 500: Internal server error. A unified status for API communication type errors.
  - `reply`

[shared B0008]

## Insert Simple Indicators, JSON

> Upload IOCs as JSON objects that you retrieved from external threat intelligence sources.\
> \
> Note: Cortex does not scan historic data, rather only new incoming data.\
> \
> \*\*Required license:\*\* Cortex XDR.

Server: `https://api-yourfqdn`

Tag `Indicator rules`

**POST** `/public_api/v1/indicators/insert_jsons` (postInsertJsons)
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Request body (application/json): The body of this request contains a JSON object with a single field: `request_data`. This field is required. Its value is an array of JSON objects, each element of which represents IOC data. Each object must include at a minimum the required fields, which are identified below. Note: Cortex recommends you send the validate field in your request call to view the API validation errors. Without sending the validate field, the API may return a reply of 'true' without any information of why the IOC failed to upload.:
- `request_data` (array of object, required)
  - `class` (string)
  - `comment` (string): A descriptive comment.
  - `expiration_date` (integer): Integer representing the indicator's expiration timestamp. This is a Unix epoch timestamp value, in milliseconds. If this indicator has no expiration, use `Never`. If this value is `NULL`, the indicator receives the indicator's type value with the default expirationdate. Valid values are: - 7 days - 30 days - 90 days - 180 days
  - `indicator` (string, required): String that identifies the indicator you want to insert into Cortex XDR.
  - `reliability` (string, enum: A, B, C, D, E, F, G): Character representing the indicator's reliability rating. Valid values are A - F. A is the most reliable, F is the least.
  - `reputation` (string, enum: GOOD, BAD, SUSPICIOUS, UNKNOWN, NO_REPUTATION): Keyword representing the indicator's reputation.
  - `severity` (string, required, enum: LOW, MEDIUM, HIGH, CRITICAL, INFO): The indicator's severity.
  - `type` (string, required, enum: HASH, IP, DOMAIN_NAME, FILENAME): The type of indicator.
  - `vendors` (array of object): A list of vendors including vendor name, reliability, and reputation.
    - `reliability` (string): Vendor reliability.
    - `reputation` (string): Vendor reputation.
    - `vendor_name` (string): Vendor name.
- `validate` (boolean): Whether to return an array of errors in the case of an unsuccessful update indicator API request.
Responses:
- 200: OK
  - `reply` (object): JSON object containing a query result.
    - `success` (boolean): Indicates if any of the IOCs were upload successfully.
    - `validation_errors` (array of object): Array of the IOCs that did not upload.
      - `error` (string): Description of the error that caused the indicator to fail upload.
      - `indicator` (string): Name of the indicator that failed to upload.
- 400: Bad Request. Got an invalid JSON.
  - `reply`
- 401: Unauthorized access. An issue occurred during authentication. This can indicate an incorrect key, id, or other invalid authentication parameters.
  - `reply`
- 402: Unauthorized access. User does not have the required license type to run this API.
  - `reply`
- 403: Forbidden access. The provided API Key does not have the required RBAC permissions to run this API.
  - `reply`
- 500: Internal server error. A unified status for API communication type errors.
  - `reply`

[shared B0008]
