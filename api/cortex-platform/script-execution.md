# Script Execution
Applies to: XSIAM
Other versions: AGENTIX `../cortex-agentix/script-execution.md`; CLOUD `script-execution~cloud.md`; XDR `script-execution~xdr.md`
src: xsiam-api/cortex-platform/script-execution

APIs executing script

## Run Snippet Code Script

> Initiate a new endpoint script execution action using provided snippet code. Cortex XDR supports sending your request in Base64.\
> \
> Required license: \*\*Cortex XSIAM Premium\*\* or \*\*Cortex XSIAM Enterprise\*\* or \*\*Cortex XSIAM NG SIEM\*\*

Server: `https://api-yourfqdn`

Tag `Script execution`

**POST** `/public_api/v1/scripts/run_snippet_code_script` (postRunSnippetCodeScript)
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Request body (application/json):
- `request_data` (object, required): A dictionary containing the API request fields.
  - `filters` (array of object, required): An array of filter fields for running the script on a number of endpoints at once.
    - `field` (string, required, enum: endpoint_id_list): String that identifies a list the filters match. Filters are based on the following keywords: - `endpoint_id_list`: List of endpoint IDs.
    - `operator` (string, required, enum: in): String that identifies the comparison operator you want to use for this filter. Valid keywords and values are: `in` - `endpoint_id_list`: List of strings
    - `value` (array of string, required): Value that this filter must match.
  - `incident_id` (string): Case ID. When included in the request, the **Run Snippet Code Script** action will appear in the **Cortex Case View Timeline** tab.
  - `snippet_code` (string, required): Section of a script you want to initiate on an endpoint.
  - `timeout` (integer, default `600`): The timeout in seconds for this execution. Default value is 600.
Responses:
- 200: Successful response
  - `reply` (object): JSON object containing the query result.
    - `action_id` (string): ID of the action initiated. ID will be used as a reference to track in the action center.
    - `endpoints_count` (integer): Number of endpoints the action was initiated on.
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

## Run Script

> Initiate a new endpoint script execution action using a script from the script library. The script can be run on up to 1000 endpoints.\
> \
> Required license: \*\*Cortex XSIAM Premium\*\* or \*\*Cortex XSIAM Enterprise\*\* or \*\*Cortex XSIAM NG SIEM\*\*

Server: `https://api-yourfqdn`

Tag `Script execution`

**POST** `/public_api/v1/scripts/run_script` (postRunScript)
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Request body (application/json):
- `request_data` (object, required): A dictionary containing the API request fields.
  - `filters` (array of object, required): Array of filter fields for running the script on a number of endpoints at once.
    - `field` (string, required, enum: endpoint_id_list): String that identifies a list the filters match. Filters are based on the following keywords: - `endpoint_id_list`: List of endpoint IDs.
    - `operator` (string, required, default `in`, enum: in): String that identifies the comparison operator you want to use for this filter. Valid keywords and values are: `in` - `endpoint_id_list`: List of strings
    - `value` (array of string, required): Value that this filter must match.
  - `incident_id` (string): Case ID. When included in the request, the **Run Script** action will appear in the **Cortex Case View Timeline** tab.
  - `parameters_values` (object): Dictionary containing the parameter name, `key`, and its value for this execution, `value`. You can obtain these values by running [Get Script Metadata](https://app.gitbook.com/s/1ZrobAtcwfCDWAJAWeuj/cortex-platform/script-execution#post-public_api-v1-scripts-get_script_metadata) API.
    - `x` (string, required)
    - `y` (integer, required)
  - `script_uid` (string, required): GUID, unique identifier of the script, returned by the [Get Scripts](https://app.gitbook.com/s/1ZrobAtcwfCDWAJAWeuj/cortex-platform/script-execution#post-public_api-v1-scripts-get_scripts) API per script.
  - `timeout` (integer, default `600`): Timeout in seconds for this execution. Default value is 600.
Responses:
- 200: Successful response
  - `reply` (object): JSON object containing the query result.
    - `action_id` (integer): ID of the action initiated. ID will be used as a reference to track in the action center.
    - `endpoints_count` (integer): Number of endpoints the action was initiated on.
    - `status` (integer): Integer representing whether the action: - 1: succeeded - 0: failed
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

## Get Script Metadata

> Get the full definitions of a specific script in the scripts library.\
> \
> Required license: \*\*Cortex XSIAM Premium\*\* or \*\*Cortex XSIAM Enterprise\*\* or \*\*Cortex XSIAM NG SIEM\*\*

Server: `https://api-yourfqdn`

Tag `Script execution`

**POST** `/public_api/v1/scripts/get_script_metadata` (postGetScriptMetadata)
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Request body (application/json):
- `request_data` (object, required): A dictionary containing the API request fields.
  - `script_uid` (string, required): Unique identifier of the script, returned by the [Get Scripts](https://app.gitbook.com/s/1ZrobAtcwfCDWAJAWeuj/cortex-platform/script-execution#post-public_api-v1-scripts-get_scripts) API per script.
Responses:
- 200: Successful response
  - `reply` (object): JSON object containing the query result.
    - `created_by` (string): Name of the user who created the script.
    - `description` (string): Description of script.
    - `entry_point` (string): name of the entry point selected for the script defined as `run`.
    - `is_high_risk` (boolean): Whether the script has a high-risk outcome.
    - `linux_supported` (boolean): Whether the script can be executed on Linux OS.
    - `macos_supported` (boolean): Whether the script can be executed on macOS.
    - `modification_date` (integer): Timestamp of when the script was last modified.
    - `name` (string): Name of script.
    - `script_id` (string): Script ID.
    - `script_input` (array of object)
      - `friendly_name` (string)
      - `name` (string)
      - `type` (string)
    - `script_output_dictionary_definitions` (array of object): When the `script_output_type` is a dictionary an array with `friendly_name`, `name`, and `type` for each output is returned. The field is empty in all other cases.
      - `friendly_name` (string)
      - `name` (string)
      - `type` (string)
    - `script_output_type` (string, enum: auto_detect, dictionary, number_list, number, string, string_list, boolean_list, ip, ip_list, boolean): Type of output.
    - `script_uid` (string): GUID, global ID of the script, used toidentify the script when executing.
    - `windows_supported` (boolean): Whether the script can be executed on Windows OS.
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

## Get Script Execution Status

> Retrieve the status of a script execution action.\
> \
> Required license: \*\*Cortex XSIAM Premium\*\* or \*\*Cortex XSIAM Enterprise\*\* or \*\*Cortex XSIAM NG SIEM\*\*

Server: `https://api-yourfqdn`

Tag `Script execution`

**POST** `/public_api/v1/scripts/get_script_execution_status` (postGetScriptExecutionStatus)
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Request body (application/json):
- `request_data` (object, required): A dictionary containing the API request fields.
  - `action_id` (string, required): Identifier of the action, can be found in Cortex XDR console **Response** > **Action Center** > **Action ID** field.
Responses:
- 200: Successful response
  - `reply` (object): JSON object containing the query result.
    - `endpoints_aborted` (integer): Number of endpoints in 'aborted' status.
    - `endpoints_canceled` (integer): Number of endpoints in 'canceled' status.
    - `endpoints_completed_successfully` (integer): Number of endpoints in 'completed successfully' status.
    - `endpoints_expired` (integer): Number of endpoints in 'expired' status.
    - `endpoints_failed` (integer): Number of endpoints in 'failed' status.
    - `endpoints_in_progress` (integer): Number of endpoints in 'in progress' status.
    - `endpoints_pending` (integer): Number of endpoints in pending status.
    - `endpoints_pending_abort` (integer): Number of endpoints in 'pending abort' status.
    - `endpoints_timeout` (integer): Number of endpoints in 'timeout' status.
    - `error_message` (string): Error message regarding permissions for running APIs or stating that the action doesn’t exist.
    - `general_status` (string): General status of the action, considering the status of all the endpoints.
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

## Get Scripts

> Get a list of scripts available in the scripts library.\
> \
> Required license: \*\*Cortex XSIAM Premium\*\* or \*\*Cortex XSIAM Enterprise\*\* or \*\*Cortex XSIAM NG SIEM\*\*

Server: `https://api-yourfqdn`

Tag `Script execution`

**POST** `/public_api/v1/scripts/get_scripts` (postGetScripts)
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Request body (application/json): You can send a request to retrieve either **all** or **filtered** results.:
- `request_data` (object, required): A dictionary containing the API request fields. An empty dictionary returns all results.
  - `filters` (array of object, required): An array of filter fields.
    - `field` (string, required, enum: name, description, created_by, script_uid, modification_date, windows_supported, linux_supported, macos_supported, is_high_risk): Identifies a list the filters match. Filters are based on the following keywords: - `name`: String of the script name. - `description`: String of the script description. - `created_by`: String of the user name of who created the script. - `script_uid`: GUID, global ID of the script, used to identify the script when executing. - `modification_date`: Timestamp of when the script was last modified. - `windows_supported`: Whether the script can be executed on Windows operating system. - `linux_supported`: Whether the script can be executed on Linux operating system. - `macos_supported`: Whether the script can be executed on Mac operating system. - `is_high_risk`: Whether the script has a high-risk outcome.
    - `operator` (string, required, enum: in, gte, lte): String that identifies the comparison operator you want to use for this filter. Valid keywords and values are: `in` - `name`, `description`, `created_by`, `script_uid`, `windows_supported`, `linux_supported`, `macos_supported`, `is_high_risk`: List of strings. `gte` / `lte` - `modification_date`: Integer in timestamp epoch milliseconds.
    - `value` (required): Value that this filter must match.
      - oneOf:
        - (array of string)
        - (boolean)
        - (integer)
      - (): Value that this filter must match.
Responses:
- 200: Successful response
  - `reply` (object): JSON object containing the query result.
    - `result_count` (integer): Number of scripts returned as result.
    - `scripts` (array of object): An array of scripts.
      - `created_by` (string): Name of the user who created the script.
      - `description` (string): Description of script.
      - `is_high_risk` (boolean): Whether the script has a high-risk outcome.
      - `linux_supported` (boolean): Whether the script can be executed on Linux OS.
      - `macos_supported` (boolean): Whether the script can be executed on macOS.
      - `modification_date` (integer): Timestamp of when the script was last modified.
      - `name` (string): Name of script.
      - `script_id` (string): Script ID.
      - `script_uid` (string): GUID, global ID of the script, used to identify the script when executing.
      - `windows_supported` (boolean): Whether the script can be executed on Windows OS.
    - `total_count` (integer): Number of total results of this filter without paging.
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

## Get Script Execution Results

> Retrieve the results of a script execution action.\
> \
> Required license: \*\*Cortex XSIAM Premium\*\* or \*\*Cortex XSIAM Enterprise\*\* or \*\*Cortex XSIAM NG SIEM\*\*

Server: `https://api-yourfqdn`

Tag `Script execution`

**POST** `/public_api/v1/scripts/get_script_execution_results` (postGetScriptExecutionResults)
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Request body (application/json):
- `request_data` (object, required): A dictionary containing the API request fields.
  - `action_id` (string, required): Action ID. This can be found in the Cortex XDR console **Response** > **Action Center** > **Action ID** field.
Responses:
- 200: Successful response
  - `reply` (object): JSON object containing the query result.
    - `date_created` (string): Timestamp in which the action was initiated.
    - `error_message` (string): Error message regarding permissions for running APIs.
    - `results` (array of object): For each endpoint Cortex XDR displays any returned value by the script. The number of the results and their name are dynamic per script.
      - `domain` (string): Domain to which the endpoint belongs.
      - `endpoint_id` (string): Endpoint ID.
      - `endpoint_ip_address` (array of string): Endpoint IP address.
      - `endpoint_name` (string): Endpoint name.
      - `endpoint_status` (string): Endpoint status.
      - `execution_status` (string): Execution status of this endpoint.
      - `failed_files` (integer): Number of files failed to retrieve.
      - `retention_date` (): Timestamp of when the retrieved files will be deleted from the server.
      - `retrieved_files` (integer): Number of successfully retrieved files.
      - `standard_output` (): The STDOUT + STDERR logged by the script during this execution.
    - `scope` (string): Number of endpoints included in this action according to the filter used to select them.
    - `script_description` (string): Description of the script executed.
    - `script_name` (string): Name of the script executed.
    - `script_parameters` (array of object): For each input parameter used in this execution, an array of `name` and `value`.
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

## Get Script Execution Result Files

> Get the files retrieved from a specific endpoint during a script execution.\
> \
> Required license: \*\*Cortex XSIAM Premium\*\* or \*\*Cortex XSIAM Enterprise\*\* or \*\*Cortex XSIAM NG SIEM\*\*

Server: `https://api-yourfqdn`

Tag `Script execution`

**POST** `/public_api/v1/scripts/get_script_execution_results_files` (postGetScriptExecutionResultsFiles)
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Request body (application/json):
- `request_data` (object, required): A dictionary containing the API request fields.
  - `action_id` (string, required): Identifier of the action, can be found in Cortex XDR console **Response** > **Action Center** > **Action ID** field.
  - `endpoint_id` (string, required): Endpoint ID.
Responses:
- 200: Successful response
  - `reply` (object): JSON object containing the query result.
    - `data` (string): A signed public link to a zip file containing the retrieved files. Link expires after 10 minutes.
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

## Get Script Code

> Get the code of a specific script in the script library.\
> \
> Required license: \*\*Cortex XSIAM Premium\*\* or \*\*Cortex XSIAM Enterprise\*\* or \*\*Cortex XSIAM NG SIEM\*\*

Server: `https://api-yourfqdn`

Tag `Script execution`

**POST** `/public_api/v1/scripts/get_script_code` (postGetScriptCode)
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Request body (application/json):
- `request_data` (object, required): A dictionary containing the API request fields.
  - `script_uid` (string, required): Unique identifier of the script, returned by the [Get Scripts](https://app.gitbook.com/s/1ZrobAtcwfCDWAJAWeuj/cortex-platform/script-execution#post-public_api-v1-scripts-get_scripts) API per script.
Responses:
- 200: Successful response
  - `reply` (string): JSON object containing the query result.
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
