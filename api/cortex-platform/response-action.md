# Response Action
Applies to: XSIAM
Other versions: CLOUD `response-action~cloud.md`; XDR `response-action~xdr.md`
src: xsiam-api/cortex-platform/response-action

APIs for response actions

## Restore File

> Restore a quarantined file on a requested endpoints.\
> When filtering by multiple fields:\
> \- Response is concatenated using AND condition (OR is not supported).\
> \- Maximum result set size is 100.\
> \- Offset is the zero-based number of cases from the start of the result set.\
> \
> \*\*Required license:\*\* Cortex XSIAM Premium or Cortex XSIAM Enterprise. In Cortex NG SIEM, requires endpoints or the Cortex Cloud Runtime Security add-on.

Server: `https://api-yourfqdn`

Tag `Response Action`

**POST** `/public_api/v1/endpoints/restore` (postRestore)
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Request body (application/json):
- `request_data` (object, required): A dictionary containing the API request fields.
  - `endpoint_id` (string): String that represents the endpoint ID. Note: if it is not specified, the request will run restore on all endpoints which relate to the quarantined file you defined.
  - `file_hash` (string, required): String that represents the file in hash. Hash must be a valid SHA256.
  - `incident_id` (integer): String representing the case ID. When included in the request, the Restore File action will appear in the Cortex Case View Timeline tab.
Responses:
- 200: Successful response
  - `reply` (object)
    - `action_id` (string)
    - `endpoints_count` (string)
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

## File Retrieval Details

> View the API required to call in order to download the file retrieved by the \[Retrieve File]\(https://app.gitbook.com/s/1ZrobAtcwfCDWAJAWeuj/cortex-platform/response-action#post-public\_api-v1-endpoints-file\_retrieval) API request according to the action ID.\
> \
> The response contains a file hash you need to download and then unzip to view:\
> 1\. Download the file.\
> \
> \<!--\
> title: "Request Example"\
> \-->\
> \`\`\` curl\
> curl -XPOST "https://api-{fqdn}/public\_api/v1/download/\<api\_value>" \
> -H "x-xdr-auth-id:{API\_KEY\_ID}"  \
> -H "Authorization:{API\_KEY}" \
> -H 'Content-Type:application/json' \
> \--output /tmp/file.zip\
> \`\`\`\
> 2\. Unzip the file: \`unzip /tmp/file.zip\`\
> \
> \*\*Required license:\*\* Cortex XSIAM Premium or Cortex XSIAM Enterprise. In Cortex NG SIEM, requires endpoints or the Cortex Cloud Runtime Security add-on.

Server: `https://api-yourfqdn`

Tag `Response Action`

**POST** `/public_api/v1/actions/file_retrieval_details` (postFileRetrievalDetails)
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Request body (application/json):
- `request_data` (object, required): A dictionary containing the API request fields.
  - `group_action_id` (string, required): The action ID of the [Retrieve File](https://app.gitbook.com/s/1ZrobAtcwfCDWAJAWeuj/cortex-platform/response-action#post-public_api-v1-endpoints-file_retrieval) API response.
Responses:
- 200: Successful response
  - `reply` (object)
    - `data` (object)
      - `endpoint_ID` (string): API required to call in order to download the retrieved result.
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

## Allow List Files

> Add files which do not exist in the allow or block lists to an allow list.\
> \
> \*\*Required license:\*\* Cortex XSIAM Premium or Cortex XSIAM Enterprise. In Cortex NG SIEM, requires endpoints or the Cortex Cloud Runtime Security add-on.

Server: `https://api-yourfqdn`

Tag `Response Action`

**POST** `/public_api/v1/hash_exceptions/allowlist` (postAllowlist)
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Request body (application/json):
- `request_data` (object, required): A dictionary containing the API request fields.
  - `comment` (string): Additional information regarding the action.
  - `hash_list` (array of string, required): A list of hashed files you want to add to the allow list. Hash must be a valid SH256.
  - `incident_id` (integer): The case ID related to the hash. When included in the request, the **Allow List** action will appear in the **Cortex Case View Timeline** tab.
Responses:
- 200: Successful response
  - (boolean): true=File successfully added to the allow list.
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

## Get Quarantine Status

> Retrieve the quarantine status for specified files.\
> \
> \*\*Required license:\*\* Cortex XSIAM Premium or Cortex XSIAM Enterprise. In Cortex NG SIEM, requires endpoints or the Cortex Cloud Runtime Security add-on.

Server: `https://api-yourfqdn`

Tag `Response Action`

**POST** `/public_api/v1/quarantine/status` (postStatus)
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Request body (application/json):
- `request_data` (object, required)
  - `files` (array of object, required): Array of endpoint IDs, filepaths, and file hash.
    - `endpoint_id` (string): Endpoint ID
    - `file_hash` (string): File path.
    - `file_path` (string): File hash. Must be a valid SHA256.
Responses:
- 200: Successful response
  - `reply` (array of object)
    - `endpoint_id` (string): Endpoint ID.
    - `file_hash` (string): File hash.
    - `file_path` (string): File path.
    - `status` (boolean): The file's status. True: The file is quarantined. False: The file is not quarantined.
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

## Quarantine Files

> Quarantine file on selected endpoints. You can select up to 1000 endpoints.\
> \
> Note: A success response means that the request reached the defined endpoints, however if the file was not found there, no quarantine action will take place. To ensure if the file has been quarantined, check the Cortex XDR Action Center.\
> \
> When filtering by multiple fields:\
> \- Response is concatenated using AND condition (OR is not supported).\
> \- Maximum result set size is 1000.\
> \- Offset is the zero-based number of cases from the start of the result set.\
> \
> \*\*Required license:\*\* Cortex XSIAM Premium or Cortex XSIAM Enterprise. In Cortex NG SIEM, requires endpoints or the Cortex Cloud Runtime Security add-on.

Server: `https://api-yourfqdn`

Tag `Response Action`

**POST** `/public_api/v1/endpoints/quarantine` (postQuarantine)
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Request body (application/json):
- `request_data` (object, required): A dictionary containing the API request fields.
  - `file_hash` (string, required): Case ID. When included in the request, the **Quarantine File** action will appear in the **Cortex Case View Timeline** tab.
  - `file_path` (string, required): The path of the file you want to quarantine. You must enter a proper path and not symbolic links.
  - `filters` (array of object, required): An array of filter fields.
    - `field` (string, required, enum: endpoint_id_list): String that identifies a list the filters match. Filters are based on the following keywords: - `endpoint_id_list`: List of endpoint IDs.
    - `operator` (string, required, enum: in): String that identifies the comparison operator you want to use for this filter. Valid keywords and values are: `in` - `endpoint_id_list`: List of strings
    - `value` (array of string, required): Value that this filter must match. Valid keywords: - `endpoint_id_list`: Array of strings
Responses:
- 200: Successful response
  - `reply` (object): JSON object containing the query result.
    - `action_id` (string): Action ID of action to quarantine selected endpoints. Response only indicates the request was successfully sent to the endpoint. To track if the file quarantine succeeded either: - In Cortex console, navigate to **Response** > **Action Center** and search for the action ID. Make sure the **Action ID** field is selected in the table **Layout** settings. - Send a [Get Action Status](https://app.gitbook.com/s/1ZrobAtcwfCDWAJAWeuj/cortex-platform/response-action#post-public_api-v1-actions-get_action_status) API request.
    - `endpoints_count` (string): Number of endpoints included in the request.
    - `status` (string): Integer representing whether the action: - 1: succeeded - 0: failed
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

## Block List Files

> Add files which do not exist in the allow or block lists to a block list. You can view the block list in the UI at \*\*Investigation & Response\*\* > Response > \*\*Action Center\*\* > \*\*Block List\*\*.\
> \
> \*\*Required license:\*\* Cortex XSIAM Premium or Cortex XSIAM Enterprise. In Cortex NG SIEM, requires endpoints or the Cortex Cloud Runtime Security add-on.

Server: `https://api-yourfqdn`

Tag `Response Action`

**POST** `/public_api/v1/hash_exceptions/blocklist` (postBlocklist)
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Request body (application/json):
- `request_data` (object, required): A dictionary containing the API request fields.
  - `comment` (string): Additional information regarding the action.
  - `hash_list` (array of string, required): A list of hashed files you want add to a block list. Hash must be a valid SH256.
  - `incident_id` (integer): The case ID related to the hash. When included in the request, the **Block List** action appears in the **Cortex Case View Timeline** tab.
Responses:
- 200: Successful response
  - (boolean): true=File successfully added to block list.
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

## Unisolate Endpoints

> Reverse the isolation of one or more endpoints in single request.\
> \
> Note: You can only send a request with either \`endpoint\_id\` to unisolate one endpoint or with filters to unisolate more than one endpoint. An error is raised if you try to use both \`endpoint\_id\` and the filters.\
> \
> \*\*Required license:\*\* Cortex XSIAM Premium or Cortex XSIAM Enterprise. In Cortex NG SIEM, requires endpoints or the Cortex Cloud Runtime Security add-on.

Server: `https://api-yourfqdn`

Tag `Response Action`

**POST** `/public_api/v1/endpoints/unisolate` (postUnisolate)
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Request body (application/json): One of `endpoint_id` of `filters` is required, but not both.:
- `request_data` (object, required): A dictionary containing the API request fields.
  - `endpoint_id` (string, required): The ID of the endpoint to unisolate. Note: this field is only required if unisolating one endpoint.
  - `filters` (array of object): An array of filter fields for unisolating a number of endpoints at once. Note: This field is only required if unisolating more than one endpoint.
    - `field` (string, required, enum: endpoint_id_list): String that identifies a list the filters match. Filters are based on the following keywords: - `endpoint_id_list`: List of endpoint IDs.
    - `operator` (string, required, enum: in): String that identifies the comparison operator you want to use for this filter. Valid keywords and values are: `in` - `endpoint_id_list`: List of strings
    - `value` (array of string, required): Value that this filter must match. Valid keywords: - `endpoint_id_list`: List of strings
  - `incident_id` (string): Case ID. When included in the request, the **Unisolate Endpoints** action will appear in the **Cortex Case View Timeline** tab.
Responses:
- 200: Successful response
  - `reply` (object): JSON object containing the query result.
    - `action_id` (string): ID of the action to unisolate selected endpoints. Response only indicates the request was successfully sent to the endpoint. To track if the endpoint was restored either: - In the Cortex XDR console, navigate to **Response** > **Action Center** > **Isolation** and search for the action ID. Make sure the **Action ID** field is selected in the table **Layout** settings. - Send a [Get Action Status](https://app.gitbook.com/s/1ZrobAtcwfCDWAJAWeuj/cortex-platform/response-action#post-public_api-v1-actions-get_action_status) API request.
    - `endpoints_count` (string): Number of endpoints included in the request.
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

## Cancel Scan Endpoints

> Cancel the scan of selected endpoints. A scan can only be aborted if the selected endpoints are in \*\*Pending\*\* or in \*\*Progress\*\* status.\
> \
> When filtering by multiple fields:\
> \- Response is concatenated using AND condition (OR is not supported).\
> \- Offset is the zero-based number of endpoints from the start of the result set.\
> \
> \*\*Required license:\*\* Cortex XSIAM Premium or Cortex XSIAM Enterprise. In Cortex NG SIEM, requires endpoints or the Cortex Cloud Runtime Security add-on.

Server: `https://api-yourfqdn`

Tag `Response Action`

**POST** `/public_api/v1/endpoints/abort_scan` (postAbortScan)
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Request body (application/json):
- `request_data` (object, required): A dictionary containing the API request fields.
  - `filters` (required): An array of filter fields to filter which endpoints to cancel scanning. To cancel scan of all endpoints, use the value "all".
    - oneOf:
      - `field` (string, required, enum: endpoint_id_list, dist_name, first_seen, last_seen, ip_list, group_name, platform, alias, isolate, hostname, username): String that identifies a list the filters match. Filters are based on the following keywords: - `endpoint_id_list`: List of endpoint IDs. - `dist_name`: Name of the distribution list. - `first_seen`: When an endpoint was first seen. - `last_seen`: When an endpoint was last seen. - `ip_list`: List of IP addresses. - `group_name`: Name of endpoint group. - `platform`: Type of operating system. - `alias`: Endpoint alias name. - `isolate`: If an endpoint has been isolated. - `hostname`: Name of host. - `username`: Name of user.
      - `operator` (string, required, enum: in, gte, lte): String that identifies the comparison operator you want to use for this filter. Valid keywords and values are: `in` - `endpoint_id_list`, `dist_name`, `group_name`, `alias`, `hostname`, `username`: List of strings - `ip_list`: List of strings, for example 192.168.5.12 - `platform`: Permitted values are `windows`, `linux`, `macos`, `android` - `isolate`: Permitted values are `isolated` or `unisolated` - `scan_status`: Permitted values are `none`, `pending`, `in_progress`, `canceled`, `aborted`, `pending_cancellation`, `success`, or `error` `gte` / `lte` - `first_seen` and `last_seen`: Integer in timestamp epoch milliseconds.
      - `value` (required): Value that this filter must match. Valid keywords: - `first_seen`, `last_seen`: Integer in timestamp epoch milliseconds, UTC timezone - `endpoint_id_list`, `dist_name`, `hostname`, `alias`, `group_name`: List of strings - `ip_list`: List of strings, for example 192.168.5.12 - `isolate`: Permitted values are `isolated` or `unisolated`. - `platform`: Permitted values are `windows`, `linux`, `macos`, or `android`.
        - oneOf:
          - (array of string)
          - (integer)
          - (string)
        - (): Value that this filter must match. Valid keywords: - `first_seen`, `last_seen`: Integer in timestamp epoch milliseconds, UTC timezone - `endpoint_id_list`, `dist_name`, `hostname`, `alias`, `group_name`: List of strings - `ip_list`: List of strings, for example 192.168.5.12 - `isolate`: Permitted values are `isolated` or `unisolated`. - `platform`: Permitted values are `windows`, `linux`, `macos`, or `android`.
      - (string)
    - (): An array of filter fields to filter which endpoints to cancel scanning. To cancel scan of all endpoints, use the value "all".
  - `incident_id` (string): Case ID. When included in the request, the **Cancel Scan Endpoints** action will appear in the **Cortex Case View Timeline** tab.
Responses:
- 200: Successful response
  - `reply` (object): JSON object containing the query result.
    - `action_id` (string): ID of action to cancel scan selected endpoints. Response only indicates the request was successfully sent to the endpoint. To track if the scan succeeded either: - In Cortex XDR console, navigate to **Response** > **Action Center** and search for the action ID. Make sure the **Action ID** field is selected in the table Layout settings. - Send a [Get Action Status](https://app.gitbook.com/s/1ZrobAtcwfCDWAJAWeuj/cortex-platform/response-action#post-public_api-v1-actions-get_action_status) API request.
    - `endpoints_count` (string): Number of endpoints included in the request.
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

## Scan Endpoints

> Run a scan on selected endpoints.\
> \- Response is concatenated using AND condition (OR is not supported).\
> \- Offset is the zero-based number of cases from the start of the result set.\
> \
> \*\*Required license:\*\* Cortex XSIAM Premium or Cortex XSIAM Enterprise. In Cortex NG SIEM, requires endpoints or the Cortex Cloud Runtime Security add-on.

Server: `https://api-yourfqdn`

Tag `Response Action`

**POST** `/public_api/v1/endpoints/scan` (postScan)
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Request body (application/json): Note: You can send a request to retrieve either **all** or **filtered** results.:
- `request_data` (object, required): A dictionary containing the API request fields.
  - `filters` (string, required, enum: all): An array of filter fields. To scan all endpoints, use the value `all`.
  - `incident_id` (string): Case ID. When included in the request, the **Scan Endpoints** action will appear in the **Cortex Case View Timeline** tab.
Responses:
- 200: Successful response
  - `reply` (object): JSON object containing the query result.
    - `action_id` (string): ID of action to scan selected endpoints. Response only indicates the request was successfully sent to the endpoint. To track if the scan was successful either: - In Cortex XDR console, navigate to **Response** > **Action Center** > **All Actions** and search for the action ID. Make sure the **Action ID** field is selected in the table **Layout** settings. - Send a [Get Action Status](https://app.gitbook.com/s/1ZrobAtcwfCDWAJAWeuj/cortex-platform/response-action#post-public_api-v1-actions-get_action_status) API request.
    - `endpoints_count` (string): Number of endpoints included in the request.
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

## Get Action Status

> Retrieve the status of the requested actions according to the action ID.\
> \
> \*\*Required license:\*\* Cortex XSIAM Premium or Cortex XSIAM Enterprise. In Cortex NG SIEM, requires endpoints or the Cortex Cloud Runtime Security add-on.

Server: `https://api-yourfqdn`

Tag `Response Action`

**POST** `/public_api/v1/actions/get_action_status` (postGetActionStatus)
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Request body (application/json):
- `request_data` (object, required): A dictionary containing the API request fields.
  - `group_action_id` (integer, required): Action ID of the selected request.
Responses:
- 200: Successful response
  - `reply` (object): JSON object containing the query result.
    - `data` (object)
      - `agent_id` (string, enum: PENDING, IN_PROGRESS, CANCELLED, PENDING_ABORT, ABORTED, EXPIRED, COMPLETED_PARTIAL, COMPLETED_SUCCESSFULLY, FAILED, TIMEOUT)
- 400: Bad Request. Got an invalid JSON.
  - `reply` (object)
    - `data` (object): JSON object containing the query result.
      - (any key: )
    - `errorReasons` (object): Returns all error messages the agent returns to allow for easier analysis.
- 401: Unauthorized access. An issue occurred during authentication. This can indicate an incorrect key, id, or other invalid authentication parameters.
  - `reply` (object)
    - `data` (object): JSON object containing the query result.
      - (any key: )
    - `errorReasons` (object): Returns all error messages the agent returns to allow for easier analysis.
- 402: Unauthorized access. User does not have the required license type to run this API.
  - `reply` (object)
    - `data` (object): JSON object containing the query result.
      - (any key: )
    - `errorReasons` (object): Returns all error messages the agent returns to allow for easier analysis.
- 403: Forbidden access. The provided API Key does not have the required RBAC permissions to run this API.
  - `reply` (object)
    - `data` (object): JSON object containing the query result.
      - (any key: )
    - `errorReasons` (object): Returns all error messages the agent returns to allow for easier analysis.
- 500: Internal server error. A unified status for API communication type errors.
  - `reply` (object)
    - `data` (object): JSON object containing the query result.
      - (any key: )
    - `errorReasons` (object): Returns all error messages the agent returns to allow for easier analysis.

## Retrieve File

> Retrieve files from selected endpoints. You can retrieve up to 20 files, from no more than 10 endpoints.\
> \- Response is concatenated using AND condition (OR is not supported).\
> \- Offset is the zero-based number of cases from the start of the result set.\
> \
> \*\*Required license:\*\* Cortex XSIAM Premium or Cortex XSIAM Enterprise. In Cortex NG SIEM, requires endpoints or the Cortex Cloud Runtime Security add-on.

Server: `https://api-yourfqdn`

Tag `Response Action`

**POST** `/public_api/v1/endpoints/file_retrieval` (post-public_api-v1-endpoints-file_retrieval)
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Request body (application/json):
- `request_data` (object, required): A dictionary containing the API request fields.
  - `files` (object, required): One of the operating system types must be included.
    - `linux` (array of string)
    - `macos` (array of string)
    - `windows` (array of string)
  - `filters` (array of object, required): An array of filter fields.
    - `field` (string, required, enum: endpoint_id_list): Identifies the field the filter must match: - `endpoint_id_list`
    - `operator` (string, required, enum: in): Identifies the comparison operator you want to use for this filter. Valid keywords and values are: `in` - 'endpoint_id_list'
    - `value` (array of string, required): Value that this filter must match. Valid keywords: - 'endpoint_id_list': List of strings.
  - `incident_id` (string): Case ID. When included in the request, the Retrieve File action will appear in the Cortex Case View Timeline tab.
Responses:
- 200: OK
  - `reply` (object): JSON object containing the query result.
    - `action_id` (string): ID of action to retrieve files from selected endpoints. Response only indicates the request was successfully sent to the endpoint. To track if the file was retrieved successfully either: in the Cortex XDR console, navigate to Response > Action Center > Isolation and search for the action ID. Make sure the Action ID field is selected in the table Layout settings by selecting the three vertical dots. To view the file, send a File Retrieval Details request.
    - `endpoints_count` (string): Number of endpoints included in the request.
    - `status` (string)
- 400: Bad Request
- 401: Unauthorized access. An issue occurred during authentication. This can indicate an incorrect key, id, or other invalid authentication parameters.
- 402: Unauthorized access. User does not have the required license type to run this API.
- 403: Forbidden access. The provided API Key does not have the required RBAC permissions to run this API.
- 500: Internal server error. A unified status for API communication type errors.

## Isolate Endpoints

> Isolate one or more endpoints in a single request. Request is limited to 1000 endpoints.\
> \
> \*\*Required license:\*\* Cortex XSIAM Premium or Cortex XSIAM Enterprise. In Cortex NG SIEM, requires endpoints or the Cortex Cloud Runtime Security add-on.

Server: `https://api-yourfqdn`

Tag `Response Action`

**POST** `/public_api/v1/endpoints/isolate` (post-public_api-v1-endpoints-isolate)
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Request body (application/json): Note: You can send a request with either `endpoint_id` for isolating one endpoint or `filters` for isolating more than one endpoint. You cannot use both parameters in the same call.:
- `request_data` (object, required): A dictionary containing the API request fields.
  - `endpoint_id` (string, required): Identifies the endpoint to isolate. Note: Only required if isolating one endpoint.
  - `filters` (array of object): Array of filtered fields for isolating a number of endpoints at once. Note: Only required if isolating more than one endpoint.
    - `field` (string, required, enum: endpoint_id_list): Identifies a list the filters match. Filters are based on the following keywords: - `endpoint_id_list`: List of endpoint IDs.
    - `operator` (string, required, enum: in): Identifies the comparison operator you want to use for this filter. Valid keywords and values are: `in` - `endpoint_id_list` —List of strings
    - `value` (array of string, required): Value that this filter must match. Valid keywords: - `endpoint_id_list`: List of strings
  - `incident_id` (string): The case ID. When included in the request, the **Isolate Endpoints action** will appear in the Cortex Case View Timeline tab.
Responses:
- 200: OK
  - `reply` (object): JSON object containing the query result.
    - `action_id` (string): Action ID to scan selected endpoints. The response only indicates the request was successfully sent to the endpoint. To track if the isolation succeeded either: - In the Cortex console, navigate to **Response** > **Action Center** > **Isolation** and search for the action ID. Make sure the Action ID field is selected in the table Layout settings by selecting the vertical ellipses. - Send a [Get Action Status](https://app.gitbook.com/s/1ZrobAtcwfCDWAJAWeuj/cortex-platform/response-action#post-public_api-v1-actions-get_action_status) request.
    - `endpoints_count` (string): Number of endpoints included in the request.
- 400: Bad Request. Got an invalid JSON.
- 401: Unauthorized access. An issue occurred during authentication. This can indicate an incorrect key, ID, or other invalid authentication parameters.
- 402: Unauthorized access. User does not have the required license type to run this API.
- 403: Forbidden access. The provided API Key does not have the required RBAC permissions to run this API.
- 500: Internal server error. A unified status for API communication type errors.

## Get triage presets

> Get all triage preset information including triage name, platform, description, created by, and triage type.> \
>> \
> \*\*Required license:\*\* Cortex XSIAM Premium. In Cortex XSIAM Enterprise and Cortex NG SIEM, requires the Forensics add-on.

Server: `https://api-yourfqdn`

Tag `Response Action`

**POST** `/public_api/v1/get_triage_presets` (post-public_api-v1-get_triage_presets)
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Request body (application/json):
- `request_data` (object)
Responses:
- 200: OK
  - `reply` (object)
    - `triage_presets` (array of object)
      - `created_by` (string): Triage was created by
      - `description` (string): Description
      - `name` (string): Triage name
      - `os` (string): Triage operating system/platform: `Windows` or `macOS`
      - `type` (string): Triage type: Online, Offline, Online/Offline
      - `uuid` (string): Preset/configuration UUID
