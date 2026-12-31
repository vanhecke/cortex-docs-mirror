# Comments
Applies to: XSIAM XDR CLOUD
src: xsiam-api/managed-services/comments, xdr-api/managed-services/comments, cortex-cloud-api/managed-services/comments

APIs for managing report comments

## Add a comment to an MTH/MDR report

> Adds a new comment to an MTH/MDR report from a child tenant.\
> \
> \*\*Validation rules:\*\*\
> \- \`xsoar\_source\_id\` is required and must be a non-empty string.\
> \- \`comment\_text\` is required, must be a string, and is limited to \*\*4096 characters\*\* by the API (the underlying column is \`VARCHAR(4096)\`).\
> \- \`comment\_created\_by\` is required and must be a non-empty string. It is \*\*not\*\* validated against tenant users.\
> \- \`path\_to\_file\` is optional. When supplied it must be a key already present in the public API GCS bucket and must begin with one of the allowed prefixes: \`send\_report/\`, \`update\_report/\`, \`add\_comment/\`, \`update\_comment/\`, \`comment/\`. Keys containing \`..\` or starting with \`/\` are rejected.\
> \- \`extract\_zip\_file\` is optional and must be a \*\*string\*\*. Only the values \`"true"\` (case-insensitive) and \`"1"\` enable extraction; every other value, including the JSON boolean \`true\`, is treated as \`false\`.\
> \
> \*\*Notes:\*\*\
> \- If \`xsoar\_source\_id\` does not match an existing report, a generic error response is returned.\
> \- The comment is always recorded with \`comment\_author\_type = CUSTOMER\` (\`is\_hunter\` is forced to \`false\` on this endpoint).\
> \- \`comment\_username\` is taken from the authenticated API key's user, not from \`comment\_created\_by\`.\
> \
> \*\*Required licenses:\*\* MDR, MTH, Managed Cortex Pro, Managed Cortex Premium.\
> \
> \*\*Permissions:\*\* Users with Instance Administrator privileges only can access these endpoints.

Server: `https://api-yourfqdn`

Authentication:
- `Authorization` (type apiKey, in header, name Authorization): API Key for authentication

Tag `Comments`

**POST** `/public_api/v1/mth/child/add_comment` (postAddComment)
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Request body (application/json, required): Request body for adding a comment to an MTH/MDR report.:
- `AddCommentRequestData`
- `request_data` (object): Request data wrapper
Responses:
- 200: Successful Response
  - `AddCommentResponse`
- 400: Bad Request - Invalid parameters or missing required fields
  - `BaseError`
- 401: Unauthorized - Invalid or missing API key
  - `BaseError`
- 403: Forbidden - Tenant not authorized for this endpoint, or the caller lacks Instance Administrator privileges
  - `BaseError`
- 500: Internal Server Error. Note: most business-logic and input-validation failures on these endpoints are also returned with HTTP 500 and `reply.err_code` 500, with the specific reason in `reply.err_extra`. Do not rely on a 400 status to detect a bad request; inspect `reply.err_extra`.
  - `BaseError`

Schemas:
- `AddCommentRequestData` (object)
  - `comment_created_by` (string, required): Email or username of the comment author. Free text; not validated against tenant users.
  - `comment_text` (string, required, maxLength 4096): The text content of the comment (maximum 4096 characters).
  - `extract_zip_file` (string, enum: true, false, 1, 0): Optional flag indicating the attachment is a zip archive to be extracted. Must be a **string**; only `"true"` (case-insensitive) or `"1"` enable extraction. A JSON boolean is rejected by type validation.
  - `path_to_file` (string): Optional storage key of an attachment already uploaded to the public API GCS bucket. Must start with one of: `send_report/`, `update_report/`, `add_comment/`, `update_comment/`, `comment/`.
  - `xsoar_source_id` (string, required): The unique identifier of the report to comment on
- `AddCommentResponse` (object)
  - `reply` (boolean): `true` when the comment was added successfully. Failures are returned as an error response, not as `false`.
- `BaseError` (object)
  - `reply` (object)
    - `err_code` (integer): Numeric error code, mirroring the HTTP status code. Most validation and business-logic failures on these endpoints return 500.
    - `err_extra` (string): Specific reason for the failure. This is the field to inspect when diagnosing a rejected request.
    - `err_msg` (string): Generic error message, for example `An error occurred while processing XDR public API`.

## Get comments for MTH/MDR reports

> Retrieves comments for a specific report or for all comments within a specified time range.\
> \
> \*\*Validation rules:\*\*\
> \- Supply either \`xsoar\_source\_id\`, or \*\*both\*\* \`start\_time\` and \`end\_time\`.\
> \- \`xsoar\_source\_id\` takes precedence: if it is present, \`start\_time\`/\`end\_time\` are ignored.\
> \- \`start\_time\` and \`end\_time\` must both be integers; supplying only one of them is equivalent to supplying neither.\
> \- \`start\_time\` must be less than or equal to \`end\_time\`.\
> \- If no usable criteria are supplied, the request fails.\
> \
> \*\*Response notes:\*\*\
> \- \`comment\_attachments\` is an \*\*array of pre-signed download URLs (strings)\*\*, not a JSON-encoded object. It is \`\[]\` when the comment has no attachments.\
> \- \`comment\_author\_type\` is the \*\*raw numeric column value\*\*: \`0\` = hunter-authored, \`1\` = customer-authored. It is not returned as the string \`"HUNTER"\`/\`"CUSTOMER"\`.\
> \- Timestamps are integers in epoch milliseconds. \`comment\_update\_time\` is \`null\` when the comment was never edited.\
> \
> \*\*Required licenses:\*\* MDR, MTH, Managed Cortex Pro, Managed Cortex Premium.\
> \
> \*\*Permissions:\*\* Users with Instance Administrator privileges only can access these endpoints.

Server: `https://api-yourfqdn`

Authentication:
- `Authorization` (type apiKey, in header, name Authorization): API Key for authentication

Tag `Comments`

**POST** `/public_api/v1/mth/child/get_comments` (postGetComments)
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Request body (application/json, required): Request body for retrieving comments for MTH/MDR reports.:
- `GetCommentsRequestData`
- `request_data` (object): Request data wrapper
Responses:
- 200: Successful Response
  - `GetCommentsResponse`
- 400: Bad Request - Invalid parameters or missing required fields
  - `BaseError`
- 401: Unauthorized - Invalid or missing API key
  - `BaseError`
- 403: Forbidden - Tenant not authorized for this endpoint, or the caller lacks Instance Administrator privileges
  - `BaseError`
- 500: Internal Server Error. Note: most business-logic and input-validation failures on these endpoints are also returned with HTTP 500 and `reply.err_code` 500, with the specific reason in `reply.err_extra`. Do not rely on a 400 status to detect a bad request; inspect `reply.err_extra`.
  - `BaseError`

[only XSIAM XDR]

Schemas:
- `GetCommentsRequestData` (object): Supply either `xsoar_source_id`, or both `start_time` and `end_time`. If `xsoar_source_id` is present the time range is ignored.
  - Supply either `xsoar_source_id`, or both `start_time` and `end_time`. If `xsoar_source_id` is present the time range is ignored.
  - `end_time` (integer int64): End timestamp in epoch milliseconds. Must be supplied together with `start_time`.
  - `start_time` (integer int64): Start timestamp in epoch milliseconds. Must be supplied together with `end_time` and must not be greater than it.
  - `xsoar_source_id` (string): The unique identifier of the report
- `GetCommentsResponse` (object)
  - `reply` (object)
    - `data` (array of `Comment`): Array of comment objects matching the query
    - `status` (boolean): Operation success status
- `BaseError` (object)
  - `reply` (object)
    - `err_code` (integer): Numeric error code, mirroring the HTTP status code. Most validation and business-logic failures on these endpoints return 500.
    - `err_extra` (string): Specific reason for the failure. This is the field to inspect when diagnosing a rejected request.
    - `err_msg` (string): Generic error message, for example `An error occurred while processing XDR public API`.
- `Comment` (object): Standalone comment object returned by `get_comments`. Keys are lower_snake_case.
  - Standalone comment object returned by `get_comments`. Keys are lower_snake_case.
  - `comment_attachments` (array of string uri): Array of time-limited pre-signed download URLs, one per attachment. Empty array when the comment has no attachments. This is **not** a JSON-encoded object.
  - `comment_author_type` (integer, enum: 0, 1): Numeric author type: `0` = hunter/analyst authored, `1` = customer authored. Returned as an integer, not a string.
  - `comment_created_by` (string): Free-text author identifier supplied when the comment was created. Not validated and not necessarily an email.
  - `comment_id` (integer): Unique identifier of the comment
  - `comment_insert_time` (integer int64): Creation timestamp in milliseconds (epoch)
  - `comment_text` (string): Text content of the comment
  - `comment_update_time` (integer int64): Last update timestamp in epoch milliseconds, or null if never edited
  - `comment_username` (string): User name of the account that created the comment
  - `xsoar_source_id` (string): Source ID of the associated report

[/only]

[only CLOUD]

Schemas:
- `GetCommentsRequestData` (object): Supply either `xsoar_source_id`, or both `start_time` and `end_time`. If `xsoar_source_id` is present the time range is ignored.
  - Supply either `xsoar_source_id`, or both `start_time` and `end_time`. If `xsoar_source_id` is present the time range is ignored.
  - `end_time` (integer int64): End timestamp in epoch milliseconds. Must be supplied together with `start_time`.
  - `start_time` (integer int64): Start timestamp in epoch milliseconds. Must be supplied together with `end_time` and must not be greater than it.
  - `xsoar_source_id` (string): The unique identifier of the report
- `GetCommentsResponse` (object)
  - `reply` (object)
    - `data` (array of `Comment`): Array of comment objects matching the query
    - `status` (boolean): Operation success status
- `BaseError` (object)
  - `reply` (object)
    - `err_code` (integer): Numeric error code, mirroring the HTTP status code. Most validation and business-logic failures on these endpoints return 500.
    - `err_extra` (string): Specific reason for the failure. This is the field to inspect when diagnosing a rejected request.
    - `err_msg` (string): Generic error message, for example `An error occurred while processing XDR public API`.
- `Comment` (object): Standalone comment object returned by `get_comments`. Keys are lower_snake_case.
  - Standalone comment object returned by `get_comments`. Keys are lower_snake_case.
  - `comment_attachments` (array of string uri): Array of time-limited pre-signed download URLs, one per attachment. Empty array when the comment has no attachments. This is **not** a JSON-encoded object.
  - `comment_author_type` (integer, enum: 0, 1): Numeric author type: `0` = hunter/analyst authored, `1` = customer authored. Returned as an integer, not a string.
  - `comment_created_by` (string): Free-text author identifier supplied when the comment was created. Not validated and not necessarily an email.
  - `comment_id` (integer): Unique identifier of the comment
  - `comment_insert_time` (integer int64): Creation timestamp in epoch milliseconds
  - `comment_text` (string): Text content of the comment
  - `comment_update_time` (integer int64): Last update timestamp in epoch milliseconds, or null if never edited
  - `comment_username` (string): User name of the account that created the comment
  - `xsoar_source_id` (string): Source ID of the associated report

[/only]
