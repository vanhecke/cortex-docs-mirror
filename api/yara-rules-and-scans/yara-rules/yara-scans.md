# YARA Scans
> Start and abort on-demand YARA scans on your endpoints.
Applies to: XSIAM XDR
src: xsiam-api/yara-rules-and-scans/yara-rules/yara-scans, xdr-api/yara-rules-and-scans/yara-rules/yara-scans

Start and abort on-demand YARA scans that run your rules against selected endpoints.

## Start a YARA scan

[only XSIAM]

> Starts an on-demand YARA scan that runs the selected rules against the selected endpoints.\
> \
> The response returns an \`action\_id\`. Use this ID to track the scan in the Cortex XSIAM console\
> and to abort the scan with the Abort a YARA scan endpoint.\
> \
> By default, the scan covers the full file system of each endpoint. To narrow the scan, set\
> \`scope\_type\` to \`include\` or \`exclude\` and list the paths in \`scope\_content\`. The two fields are\
> interdependent: if you provide one, you must provide the other.\
> \
> Paths in \`scope\_content\` must use Windows format with backslashes, and can be a drive path\
> (\`C:\Windows\System32\`), an environment variable (\`%WINDIR%\System32\`), a UNC path\
> (\`\\\server\share\`), or a wildcard pattern (\`\*.exe\`).\
> \
> \{% hint style="info" %\}\
> A single scan accepts up to 500 rules, up to 2000 endpoints, and up to 50 scope paths. YARA\
> scans run on Windows endpoints with agent version 9.4.0 or later.\
> \{% endhint %\}\
> \
> Required licenses: Requires Cortex XSIAM Enterprise, Premium, or any other Cortex XSIAM license that includes endpoints.\
> \
> \*\*Required permission:\*\* Response > Action Center > View/Edit

[/only]

[only XDR]

> Starts an on-demand YARA scan that runs the selected rules against the selected endpoints.\
> \
> The response returns an \`action\_id\`. Use this ID to track the scan in the Cortex XDR console\
> and to abort the scan with the Abort a YARA scan endpoint.\
> \
> By default, the scan covers the full file system of each endpoint. To narrow the scan, set\
> \`scope\_type\` to \`include\` or \`exclude\` and list the paths in \`scope\_content\`. The two fields are\
> interdependent: if you provide one, you must provide the other.\
> \
> Paths in \`scope\_content\` must use Windows format with backslashes, and can be a drive path\
> (\`C:\Windows\System32\`), an environment variable (\`%WINDIR%\System32\`), a UNC path\
> (\`\\\server\share\`), or a wildcard pattern (\`\*.exe\`).\
> \
> \{% hint style="info" %\}\
> A single scan accepts up to 500 rules, up to 2000 endpoints, and up to 50 scope paths. YARA\
> scans run on Windows endpoints with agent version 9.4.0 or later.\
> \{% endhint %\}\
> \
> Required licenses: Requires a Cortex XDR license that includes endpoints.\
> \
> \*\*Required permission:\*\* Response > Action Center > View/Edit

[/only]

Server: `https://api-yourfqdn`

Authentication:
- `api-key-header-authorization` (type apiKey, in header, name Authorization): The API key.
- `api-key-header-x-xdr-auth-id` (type apiKey, in header, name x-xdr-auth-id): The API key ID.

Tag `YARA Scans`

**POST** `/public_api/v1/endpoints/start_yara_scan/` (startYaraScan)
Request body (application/json, required): The scan definition.:
- `YaraStartScanRequest`
Responses:
- 200: The scan was created successfully.
  - `YaraStartScanResponse`
- 400: Bad request. The request was malformed or contained invalid parameters.
  - `ErrorResponse`
- 401: Unauthorized. Authentication credentials are missing or invalid.
  - `ErrorResponse`
- 402: Payment required. Your tenant does not have the required license, or the YARA rules and scans feature is not enabled.
  - `ErrorResponse`
- 403: Forbidden. The API key does not have the required permissions.
  - `ErrorResponse`
- 500: Internal server error.
  - `ErrorResponse`

Schemas:
- `YaraStartScanRequest` (object): Request to start an on-demand YARA scan.
  - Request to start an on-demand YARA scan.
  - `request_data` (object, required): The scan definition.
    - `endpoint_ids` (array of string, required, minItems 1, maxItems 2000): The IDs of the endpoints to scan. Provide at least 1 ID and no more than 2000 IDs.
    - `rule_ids` (array of string, required, minItems 1, maxItems 500): The IDs of the YARA rules to scan with. Provide at least 1 ID and no more than 500 IDs. Duplicate values are rejected.
    - `scan_name` (string, required, minLength 1, maxLength 100): A name for the scan, used to identify it in the Cortex console.
    - `scope_content` (array of string, maxItems 50): The file or folder paths to include in or exclude from the scan, up to 50 paths. Required when `scope_type` is provided. Paths must use Windows format with backslashes.
    - `scope_type` (string, enum: include, exclude): Whether `scope_content` lists paths to scan or paths to skip. Required when `scope_content` is provided. When omitted, the scan covers the full file system.
- `YaraStartScanResponse` (object): The identifier of the scan that was created.
  - The identifier of the scan that was created.
  - `reply` (object)
    - `action_id` (integer): The ID of the scan action. Use this value to track or abort the scan.
- `ErrorResponse` (object): Standard error response returned when a request fails.
  - Standard error response returned when a request fails.
  - `reply` (object): Error details container.
    - `err_code` (integer): Numeric error code identifying the type of error.
    - `err_extra` (string): Additional context about the error, if available.
    - `err_msg` (string): Human-readable error message describing what went wrong.

## Abort a YARA scan

[only XSIAM]

> Aborts a running YARA scan.\
> \
> Pass the \`action\_id\` returned by the Start a YARA scan endpoint. Cortex creates a separate abort\
> action and returns its ID in the response, so the \`action\_id\` in the response differs from the\
> one you sent.\
> \
> Aborting stops the scan on endpoints that have not finished. Results already reported by\
> endpoints that completed the scan are retained.\
> \
> Required licenses: Requires Cortex XSIAM Enterprise, Premium, or any other Cortex XSIAM license that includes endpoints.\
> \
> \*\*Required permission:\*\* Response > Action Center > View/Edit

[/only]

[only XDR]

> Aborts a running YARA scan.\
> \
> Pass the \`action\_id\` returned by the Start a YARA scan endpoint. Cortex creates a separate abort\
> action and returns its ID in the response, so the \`action\_id\` in the response differs from the\
> one you sent.\
> \
> Aborting stops the scan on endpoints that have not finished. Results already reported by\
> endpoints that completed the scan are retained.\
> \
> Required licenses: Requires a Cortex XDR license that includes endpoints.\
> \
> \*\*Required permission:\*\* Response > Action Center > View/Edit

[/only]

Server: `https://api-yourfqdn`

Authentication:
- `api-key-header-authorization` (type apiKey, in header, name Authorization): The API key.
- `api-key-header-x-xdr-auth-id` (type apiKey, in header, name x-xdr-auth-id): The API key ID.

Tag `YARA Scans`

**POST** `/public_api/v1/endpoints/abort_yara_scan/` (abortYaraScan)
Request body (application/json, required): The scan to abort.:
- `YaraAbortScanRequest`
Responses:
- 200: The abort action was created successfully.
  - `YaraAbortScanResponse`
- 400: Bad request. The request was malformed or contained invalid parameters.
  - `ErrorResponse`
- 401: Unauthorized. Authentication credentials are missing or invalid.
  - `ErrorResponse`
- 402: Payment required. Your tenant does not have the required license, or the YARA rules and scans feature is not enabled.
  - `ErrorResponse`
- 403: Forbidden. The API key does not have the required permissions.
  - `ErrorResponse`
- 404: Not found. No scan matches the specified `action_id`.
  - `ErrorResponse`
- 500: Internal server error.
  - `ErrorResponse`

Schemas:
- `YaraAbortScanRequest` (object): Request to abort a running YARA scan.
  - Request to abort a running YARA scan.
  - `request_data` (object, required): The request payload envelope.
    - `action_id` (integer, required, minimum 1): The ID of the scan action to abort, as returned by the Start a YARA scan endpoint.
- `YaraAbortScanResponse` (object): The identifier of the abort action that was created.
  - The identifier of the abort action that was created.
  - `reply` (object)
    - `action_id` (integer): The ID of the abort action. This differs from the ID of the scan being aborted.
- `ErrorResponse` (object): Standard error response returned when a request fails.
  - Standard error response returned when a request fails.
  - `reply` (object): Error details container.
    - `err_code` (integer): Numeric error code identifying the type of error.
    - `err_extra` (string): Additional context about the error, if available.
    - `err_msg` (string): Human-readable error message describing what went wrong.
