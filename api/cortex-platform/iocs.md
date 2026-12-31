# IOCs
Applies to: XSIAM XDR CLOUD
src: xsiam-api/cortex-platform/iocs, xdr-api/cortex-platform/iocs, cortex-cloud-api/cortex-platform/iocs

APIs for managing IOCs

[only XSIAM]

## Insert Simple Indicators, CSV

> Upload IOCs in CSV format that you retrieved from external threat intelligence sources. \
> \
> Note: Cortex XDR does not scan historic data, but rather only new incoming data.\
> \
> Required license: \*\*Cortex XSIAM Premium\*\* or \*\*Cortex XSIAM Enterprise\*\* or \*\*Cortex XSIAM NG SIEM\*\*

Server: `https://api-yourfqdn`

Tag `IOCs`

**POST** `/public_api/v1/indicators/insert_csv` (postInsertCsv)
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Request body (application/json):
- `request_data` (string, required): The body of this request contains a JSON object with a single field: `request_data`. This field is required. Its value is as string containing two or more comma-separated lines. The first line must contain the CSV header. All subsequent lines must represent IOC data. Each line must include at a minimum the required CSV fields, which are identified below. To help you validate the upload, you can send a separate validate field to view an array of errors with an unsuccessful call. For the complete list of supported fields, see [Insert CSV Fields](https://app.gitbook.com/s/1ZrobAtcwfCDWAJAWeuj/cortex-platform/cortex-platform-papi-tables#insert-csv-fields).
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
> Note: Cortex XSIAM does not scan historic data, rather only new incoming data.\
> \
> Required license: \*\*Cortex XSIAM Premium\*\* or \*\*Cortex XSIAM Enterprise\*\* or \*\*Cortex XSIAM NG SIEM\*\*

Server: `https://api-yourfqdn`

Tag `IOCs`

**POST** `/public_api/v1/indicators/insert_jsons` (postInsertJsons)
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Request body (application/json): The body of this request contains a JSON object with a single field: `request_data`. This field is required. Its value is an array of JSON objects, each element of which represents IOC data. Each object must include at a minimum the required fields, which are identified below. Note: Cortex XSIAM recommends you send the validate field in your request call to view the API validation errors. Without sending the validate field, the API may return a reply of 'true' without any information of why the IOC failed to upload.:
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

[/only]

## Get Indicators (IOCs)

[only XSIAM CLOUD]

> Get a list of IOCs. You can return all IOCs or filter results. You can also return extended results with all details included.> \
> \- The response is concatenated using AND condition (OR is not supported).> \
> \- The maximum result set size is >100.> \
> \- Offset is the zero-based number of incidents from the start of the result set.> \
>> \
> UI navigation: \*\*CORTEX\*\* > \*\*Threat Management\*\* > \*\*Detection Rules\*\* > \*\*IOC\*\*.> \
>> \
> You must have \*\*Rules Edit\*\* permissions to run this endpoint.>

[/only]

[only XDR]

> Get a list of IOCs. You can return all IOCs or filter results. You can also return extended results with all details included.> \
> \- The response is concatenated using AND condition (OR is not supported).> \
> \- The maximum result set size is >100.> \
> \- Offset is the zero-based number of incidents from the start of the result set.> \
>> \
> You must have \*\*Rules Edit\*\* permissions to run this endpoint.>

[/only]

Server: `https://api-yourfqdn`

Tag `IOCs`

[only XSIAM]

**POST** `/public_api/v1/indicators/get` (post-public_api-v1-indicators-get)
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Request body (application/json):
- `request_data` (object, required)
  - `extended_view` (boolean)
  - `filters` (array of object): An array of filter fields.
    - `field` (string, enum: indicator, type, severity, expiration_date, default_expiration_enabled, comment, reputation, reliability): Identifies the IOC field the filter is matching. Filters are based on the following keywords: - `indicator`: Indicator. - `type`: Indicator type. - `severity`: Indicator severity. - `expiration_date`: Expiration date in epoch milliseconds. - `default_expiration_enabled`: Whether the default expiration is enabled. - `comment`: Comment. - `reputation`: Reputation level. - `reliability`: Reliability level.
    - `operator` (string, enum: EQ, NEQ, IN, GTE, LTE): Identifies the comparison operator you want to use for this filter. Valid keywords are: `gte` / `lte` - `expiration_date`: Integer in timestamp epoch milliseconds `EQ` / `NEQ` - `indicator`: String - `type`: String - `severity`: String - `default_expiration_enabled`: Boolean - `comment`: String - `reputation`: String - `reliability`: String
    - `value` (): Value that this filter must match. The contents of this field will differ depending on the IOC field that you specified for this filter: - `indicator`, `comment`: String. - `type`: String, can be one of the following: `hash`, `ip`, `path`, `domain_name`, `filename`, `mixed`. - `severity`: String, can be one of the following: `SEV_010_INFO`, `SEV_020_LOW`, `SEV_030_MEDIUM`, `SEV_040_HIGH` - `expiration_date`: Integer representing the number of milliseconds after the Unix epoch, UTC timezone. - `default_expiration_enabled`: Boolean value: `true` or `false`. - `comment`: String. - `reputation`: String, can be one of the following: `good`, `bad`, `suspicious`, `unknown`, `no_reputation`. - `reliability`: String, can be one of the following: `A`, `B`, `C`, `D`, `E`, `F`, `G`.
  - `search_from` (integer): Integer representing the starting offset within the query result set from which you want indicators returned. Indicators are returned as a zero-based list. Any indicator indexed less than this value is not returned in the final result set and defaults to zero.
  - `search_to` (integer): Integer representing the end offset within the result set after which you do not want indicators returned. Indicators in the indicator list that are indexed higher than this value are not returned in the final results set. Defaults to >100, which returns all indicators to the end of the list.
Responses:
- 200: OK
  - `objects` (array of object)
    - `comment` (string)
    - `expiration_date` (integer)
    - `indicator` (string)
    - `rule_id` (integer)
    - `severity` (string)
    - `type` (string)
  - `objects_count` (integer)
  - `objects_type` (string)
- 400: Bad Request. Got invalid JSON.
  - `reply`
- 401: Unauthorized access. An issue occurred during authentication. This can indicate an incorrect key, id, or other invalid authentication parameters.
  - `reply`
- 402: Unauthorized access. User does not have the required license type to run this API.
  - `reply`
- 403: Forbidden access. The provided API Key does not have the required RBAC permissions to run this API.
  - `reply`
- 500: Internal server error. A unified status for API communication type errors.
  - `reply`

[/only]

[only XDR CLOUD]

**POST** `/public_api/v1/indicators/get` (post-public_api-v1-indicators-get)
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Request body (application/json):
- `request_data` (object, required)
  - `extended_view` (boolean)
  - `filters` (array of object): An array of filter fields.
    - `field` (string, enum: indicator, type, severity, expiration_date, default_expiration_enabled, comment, reputation, reliability): Identifies the IOC field the filter is matching. Filters are based on the following keywords: - `indicator`: Indicator. - `type`: Indicator type. - `severity`: Indicator severity. - `expiration_date`: Expiration date in epoch milliseconds. - `default_expiration_enabled`: Whether the default expiration is enabled. - `comment`: Comment. - `reputation`: Reputation level. - `reliability`: Reliability level.
    - `operator` (string, enum: EQ, NEQ, IN, GTE, LTE): Identifies the comparison operator you want to use for this filter. Valid keywords are: `gte` / `lte` - `expiration_date`: Integer in timestamp epoch milliseconds `EQ` / `NEQ` - `indicator`: String - `type`: String - `severity`: String - `default_expiration_enabled`: Boolean - `comment`: String - `reputation`: String - `reliability`: String
    - `value` (): Value that this filter must match. The contents of this field will differ depending on the IOC field that you specified for this filter: - `indicator`, `comment`: String. - `type`: String, can be one of the following: `hash`, `ip`, `path`, `domain_name`, `filename`, `mixed`. - `severity`: String, can be one of the following: `SEV_010_INFO`, `SEV_020_LOW`, `SEV_030_MEDIUM`, `SEV_040_HIGH` - `expiration_date`: Integer representing the number of milliseconds after the Unix epoch, UTC timezone. - `default_expiration_enabled`: Boolean value: `true` or `false`. - `comment`: String. - `reputation`: String, can be one of the following: `good`, `bad`, `suspicious`, `unknown`, `no_reputation`. - `reliability`: String, can be one of the following: `A`, `B`, `C`, `D`, `E`, `F`, `G`.
      - oneOf:
        - (array of )
        - (integer)
        - (string)
        - (boolean)
      - (): Value that this filter must match. The contents of this field will differ depending on the IOC field that you specified for this filter: - `indicator`, `comment`: String. - `type`: String, can be one of the following: `hash`, `ip`, `path`, `domain_name`, `filename`, `mixed`. - `severity`: String, can be one of the following: `SEV_010_INFO`, `SEV_020_LOW`, `SEV_030_MEDIUM`, `SEV_040_HIGH` - `expiration_date`: Integer representing the number of milliseconds after the Unix epoch, UTC timezone. - `default_expiration_enabled`: Boolean value: `true` or `false`. - `comment`: String. - `reputation`: String, can be one of the following: `good`, `bad`, `suspicious`, `unknown`, `no_reputation`. - `reliability`: String, can be one of the following: `A`, `B`, `C`, `D`, `E`, `F`, `G`.
  - `search_from` (integer): Integer representing the starting offset within the query result set from which you want indicators returned. Indicators are returned as a zero-based list. Any indicator indexed less than this value is not returned in the final result set and defaults to zero.
  - `search_to` (integer): Integer representing the end offset within the result set after which you do not want indicators returned. Indicators in the indicator list that are indexed higher than this value are not returned in the final results set. Defaults to >100, which returns all indicators to the end of the list.
Responses:
- 200: OK
  - `objects` (array of object)
    - `comment` (string)
    - `expiration_date` (integer)
    - `indicator` (string)
    - `rule_id` (integer)
    - `severity` (string)
    - `type` (string)
  - `objects_count` (integer)
  - `objects_type` (string)
- 400: Bad Request. Got invalid JSON.
  - `reply`
- 401: Unauthorized access. An issue occurred during authentication. This can indicate an incorrect key, id, or other invalid authentication parameters.
  - `reply`
- 402: Unauthorized access. User does not have the required license type to run this API.
  - `reply`
- 403: Forbidden access. The provided API Key does not have the required RBAC permissions to run this API.
  - `reply`
- 500: Internal server error. A unified status for API communication type errors.
  - `reply`

[/only]

[shared B0008]

## Insert or update IOCs

> Insert new IOCs or update existing IOCs.\
> \
> \*\*Note:\*\* The IOC \`rule\_id\` is tenant specific and can't be used across tenants. Inserting IOCs with the same \`rule\_id\` as an existing IOC on that tenant will overwrite the existing IOC.\
> \
> Requires the granular RBAC permission for this feature.

Server: `https://api-yourfqdn`

Tag `IOCs`

**POST** `/public_api/v1/indicators/insert` (post-public_api-v1-indicators-insert)
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Request body (application/json):
- `request_data` (array of object, required)
  - `comment` (string)
  - `default_expiration_enabled` (boolean)
  - `expiration_date` (integer)
  - `indicator` (string)
  - `reliability` (enum: A, B, C, D, E, F, G)
  - `reputation` (enum: GOOD, BAD, SUSPICIOUS, UNKNOWN, NO_REPUTATION)
  - `rule_id` (number)
  - `severity` (enum: SEV_010_INFO, SEV_020_LOW, SEV_030_MEDIUM, SEV_040_HIGH)
  - `type` (enum: HASH, IP, PATH, DOMAIN_NAME, FILENAME, MIXED)
Responses:
- 200: OK
  - `added_objects` (array of object): List of IOC objects added.
    - `id` (integer)
    - `status` (string)
  - `errors` (array of string): List of errors, if any.
  - `updated_objects` (array of object): List of IOC objects updated.
    - `id` (integer)
    - `status` (string)
- 400: Bad Request. Got invalid JSON.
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

## Delete Indicators (IOCs)

> Delete IOCs selected by filter.\
> \
> Requires the granular RBAC permission for this feature.

Server: `https://api-yourfqdn`

Tag `IOCs`

[only XSIAM]

**POST** `/public_api/v1/indicators/delete` (post-public_api-v1-indicators-delete)
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Request body (application/json):
- `request_data` (object, required)
  - `filters` (array of object): An array of filter fields.
    - `field` (enum: indicator, type, severity, expiration_date, default_expiration_enabled, comment, reputation, reliability): Identifies the IOC field the filter is matching. Filters are based on the following keywords: - `indicator`: Indicator. - `type`: Indicator type. - `severity`: Indicator severity. - `expiration_date`: Expiration date in epoch milliseconds. - `default_expiration_enabled`: Whether the default expiration is enabled. - `comment`: Comment. - `reputation`: Reputation level. - `reliability`: Reliability level.
    - `operator` (string, enum: EQ, NEQ, IN, GTE, LTE): Identifies the comparison operator you want to use for this filter. Valid keywords are: `gte` / `lte` - `expiration_date`: Integer in timestamp epoch milliseconds `EQ` / `NEQ` - `indicator`: String - `type`: String - `severity`: String - `default_expiration_enabled`: Boolean - `comment`: String - `reputation`: String - `reliability`: String
    - `value` (): Value that this filter must match. The contents of this field will differ depending on the IOC field that you specified for this filter: - `indicator`, `comment`: String. - `type`: String, can be one of the following: `hash`, `ip`, `path`, `domain_name`, `filename`, `mixed`. - `severity`: String, can be one of the following: `SEV_010_INFO`, `SEV_020_LOW`, `SEV_030_MEDIUM`, `SEV_040_HIGH` - `expiration_date`: Integer representing the number of milliseconds after the Unix epoch, UTC timezone. - `default_expiration_enabled`: Boolean value: `true` or `false`. - `comment`: String. - `reputation`: String, can be one of the following: `good`, `bad`, `suspicious`, `unknown`, `no_reputation`. - `reliability`: String, can be one of the following: `A`, `B`, `C`, `D`, `E`, `F`, `G`.
Responses:
- 200: OK
  - `objects` (array of integer)
  - `objects_count` (integer)
- 400: Bad Request. Got invalid JSON.
  - `reply`
- 401: Unauthorized access. An issue occurred during authentication. This can indicate an incorrect key, id, or other invalid authentication parameters.
  - `reply`
- 402: Unauthorized access. User does not have the required license type to run this API.
  - `reply`
- 403: Forbidden access. The provided API Key does not have the required RBAC permissions to run this API.
  - `reply`
- 500: Internal server error. A unified status for API communication type errors.
  - `reply`

[/only]

[only XDR CLOUD]

**POST** `/public_api/v1/indicators/delete` (post-public_api-v1-indicators-delete)
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Request body (application/json):
- `request_data` (object, required)
  - `filters` (array of object): An array of filter fields.
    - `field` (enum: indicator, type, severity, expiration_date, default_expiration_enabled, comment, reputation, reliability): Identifies the IOC field the filter is matching. Filters are based on the following keywords: - `indicator`: Indicator. - `type`: Indicator type. - `severity`: Indicator severity. - `expiration_date`: Expiration date in epoch milliseconds. - `default_expiration_enabled`: Whether the default expiration is enabled. - `comment`: Comment. - `reputation`: Reputation level. - `reliability`: Reliability level.
    - `operator` (string, enum: EQ, NEQ, IN, GTE, LTE): Identifies the comparison operator you want to use for this filter. Valid keywords are: `gte` / `lte` - `expiration_date`: Integer in timestamp epoch milliseconds `EQ` / `NEQ` - `indicator`: String - `type`: String - `severity`: String - `default_expiration_enabled`: Boolean - `comment`: String - `reputation`: String - `reliability`: String
    - `value` (): Value that this filter must match. The contents of this field will differ depending on the IOC field that you specified for this filter: - `indicator`, `comment`: String. - `type`: String, can be one of the following: `hash`, `ip`, `path`, `domain_name`, `filename`, `mixed`. - `severity`: String, can be one of the following: `SEV_010_INFO`, `SEV_020_LOW`, `SEV_030_MEDIUM`, `SEV_040_HIGH` - `expiration_date`: Integer representing the number of milliseconds after the Unix epoch, UTC timezone. - `default_expiration_enabled`: Boolean value: `true` or `false`. - `comment`: String. - `reputation`: String, can be one of the following: `good`, `bad`, `suspicious`, `unknown`, `no_reputation`. - `reliability`: String, can be one of the following: `A`, `B`, `C`, `D`, `E`, `F`, `G`.
      - oneOf:
        - (integer)
        - (boolean)
        - (string)
        - (array of )
      - (): Value that this filter must match. The contents of this field will differ depending on the IOC field that you specified for this filter: - `indicator`, `comment`: String. - `type`: String, can be one of the following: `hash`, `ip`, `path`, `domain_name`, `filename`, `mixed`. - `severity`: String, can be one of the following: `SEV_010_INFO`, `SEV_020_LOW`, `SEV_030_MEDIUM`, `SEV_040_HIGH` - `expiration_date`: Integer representing the number of milliseconds after the Unix epoch, UTC timezone. - `default_expiration_enabled`: Boolean value: `true` or `false`. - `comment`: String. - `reputation`: String, can be one of the following: `good`, `bad`, `suspicious`, `unknown`, `no_reputation`. - `reliability`: String, can be one of the following: `A`, `B`, `C`, `D`, `E`, `F`, `G`.
Responses:
- 200: OK
  - `objects` (array of integer)
  - `objects_count` (integer)
- 400: Bad Request. Got invalid JSON.
  - `reply`
- 401: Unauthorized access. An issue occurred during authentication. This can indicate an incorrect key, id, or other invalid authentication parameters.
  - `reply`
- 402: Unauthorized access. User does not have the required license type to run this API.
  - `reply`
- 403: Forbidden access. The provided API Key does not have the required RBAC permissions to run this API.
  - `reply`
- 500: Internal server error. A unified status for API communication type errors.
  - `reply`

[/only]

[shared B0008]
