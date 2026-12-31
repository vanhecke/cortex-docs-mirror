# Attack Surface Management
Applies to: XDR
Other versions: CLOUD `attack-surface-management.md`; XSIAM `attack-surface-management~xsiam.md`
src: xdr-api/cortex-platform/attack-surface-management

APIs for attack surface management

## Bulk Update Vulnerability Tests

> Enable or disable vulnerability tests.\
> \
> To view vulnerability test results, use the \[Get All Services]\(https://app.gitbook.com/s/1ZrobAtcwfCDWAJAWeuj/cortex-platform/attack-surface-management#post-public\_api-v1-assets-get\_external\_services) or \[Get Service Details]\(https://app.gitbook.com/s/1ZrobAtcwfCDWAJAWeuj/cortex-platform/attack-surface-management#post-public\_api-v1-assets-get\_external\_service) endpoints.\
> \
> \*\*Required license:\*\* Requires the Cortex Cloud Posture Management add-on.

Server: `https://api-yourfqdn`

Tag `Attack surface management`

**POST** `/public_api/v1/assets/bulk_update_vulnerability_tests` (post-public_api-v1-assets-bulk_update_vulnerability_tests)
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Request body (application/json):
- `request_data` (object)
  - `status` (string, enum: Enabled, Disabled)
  - `test_names` (array of string): Names of tests, for example ["test1", "test2", "test3"]
Responses:
- 200: OK

## Upload assets to the inventory

> Upload domains (paid-level domains (PLD) and subdomains) and IPv4 address ranges. You can upload up to 500 IP address ranges or domains in each request.\
> \
> You must assign the uploaded assets to at least one attributed organization by using the \`attributed\_organizations\` field. The \`business\_units\` field is no longer supported on this endpoint.\
> \
> You must have \*\*Instance Administrator\*\* permissions to run this endpoint.\
> \
> \*\*Required license:\*\* Cortex XDR with the ASM add-on.

Server: `https://api-yourfqdn`

Tag `Attack surface management`

**POST** `/public_api/v1/asm_management/upload_asm_data` (post-public_api-v1-asm_management-upload_asm_data)
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Request body (application/json): The assets to upload and the attributed organizations to assign them to.:
- `request_data` (object, required): A dictionary containing the API request fields.
  - `asset_identifiers` (array of string, required): A list of one or more assets you want to add to the inventory in the specified asset type. For IP ranges, the accepted format is first-last or CIDR format. Individual IP addresses can be listed using either CIDR notation (for example, 8.8.8.8/32) or first-last format (for example, 8.8.8.8-8.8.8.8).
  - `asset_type` (string, required, enum: ip_range, domain): The type of asset being added.
  - `attributed_organizations` (array of string, required, minItems 1): List of one or more attributed organization IDs or names to assign the uploaded assets to. You can pass an ID with or without the `AO:` prefix. If an attributed organization name contains a comma, use its ID instead. To list attributed organization IDs and names, use the Get attributed organizations endpoint.
  - `request_type` (string, required, enum: Addition): The action to take on the specified assets. Currently only `addition` is supported, to add the assets to the inventory.
Responses:
- 200: OK
  - `reply` (string)
- 400: Bad Request
  - `reply`
- 401: Unauthorized
  - `reply`
- 402: Payment Required
  - `reply`
- 403: Forbidden
  - `reply`
- 500: Internal Server Error
  - `reply`

[shared B0008]

## Remove Assets

> Remove certificates, domains (paid-level domains and subdomains), and IPv4 address ranges from your inventory. Remove up to 500 certificates, domains, or IP ranges per request.\
> \
> Removed assets appear the Asset Uploads/Removals table with the status \*\*Removed\*\*. Within 24 hours of submitting your request, assets are removed from the inventory. Within a few days, related cases, alerts, and services are also removed.\
> You cannot remove an asset that was uploaded in a previous upload request. \
> \
> When you remove a paid-level domain, related subdomains are also removed. When you remove an IPv4 range, the individual IPv4 addresses in that range are also removed.\
> \
> Required role: Instance Admin \
> \
> \*\*Required license:\*\* Cortex XDR with the ASM add-on.

Server: `https://api-yourfqdn`

Tag `Attack surface management`

**POST** `/public_api/v1/asm_management/remove_asm_data` (post-public_api-v1-asm_management-remove_asm_data)
Headers: `authorization` (string, required): {api-key}; `x-xdr-auth-id` (string, required): {api-key-id}
Request body (application/json): The assets to remove.:
- `request_data` (object, required): A dictionary containing the API request fields.
  - `asset_identifiers` (array of string, required): A list of one or more assets you want to add to the inventory. Note the following: - All assets in a request must be of the same asset type. - For IP ranges, the accepted format is first-last or CIDR format. - Individual IP addresses can be listed using either CIDR notation (for example, 8.8.8.8/32) or first-last format (for example, 8.8.8.8-8.8.8.8).
  - `asset_type` (string, required, enum: certificate, domain, ip_range): The type of asset being removed.
Responses:
- 200: OK
  - `reply` (string)
- 400: Bad Request
  - `DefaultApiErrorResponse`
- 401: Unauthorized. An issue occurred during authentication. This can indicate an incorrect key, id, or other invalid authentication parameters.
  - `DefaultApiErrorResponse`
- 402: Unauthorized access. User does not have the required license type to run this API.
  - `DefaultApiErrorResponse`
- 403: Forbidden access. The provided API Key does not have the required RBAC permissions to run this API.
  - `DefaultApiErrorResponse`
- 422: Unprocessable Entity
  - `Error`
- 500: Internal Server Error. A unified status for API communication type errors.
  - `DefaultApiErrorResponse`

Schemas:
- `DefaultApiErrorResponse` (object)
  - `reply` (required): The query results upon error.
    - allOf:
      - `GenericReply`
    - (): The query results upon error.
- `Error` (object)
  - `code` (integer): Error code
  - `errors` (object): Errors
  - `message` (string): Additional context or details about the error
  - `status` (string): Error name
- `GenericReply` (object)
  - `err_code` (string): HTTP response code.
  - `err_extra` (string): Additional information describing the error.
  - `err_msg` (string): Error message.

## Get attributed organizations

> Get a list of the attributed organizations in your tenant, with filtering, sorting, and pagination. Use the returned IDs or names in the \`attributed\_organizations\` field of the Upload assets to the inventory endpoint.\
> \
> Results are sorted by \`attributed\_organization\_name\` in ascending order by default. Each request returns up to 5,000 results.\
> \
> \*\*Required license:\*\* Cortex XDR with the ASM add-on.

Server: `https://api-yourfqdn`

Tag `Attack surface management`

**POST** `/public_api/v1/asm_management/get_attributed_organizations` (post-public_api-v1-asm_management-get_attributed_organizations)
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Request body (application/json, required): You can send a request to retrieve either all or filtered results.:
- `request_data` (object): Filtering, sorting, and pagination options. An empty object returns all attributed organizations, up to the page size.
  - `filters` (array of object): A list of filter criteria. All filters are combined with AND.
    - `field` (string, required, enum: attributed_organization_id, attributed_organization_name, parent_id): The field to filter by.
    - `operator` (string, required, enum: in, contains, eq, neq, not_contains): The comparison operator. All operators can be used with all filter fields.
    - `value` (required): The value to compare. Use an array of strings with `in`, and a string with all other operators.
      - oneOf:
        - (string)
        - (array of string)
      - (): The value to compare. Use an array of strings with `in`, and a string with all other operators.
  - `next_page_token` (string): The page token returned by the previous request. Pass it to get the next page of results.
  - `search_from` (integer, minimum 0, default `0`): The zero-based index of the first result to return.
  - `search_to` (integer, minimum 1, default `5000`): The index after the last result to return. `search_to` minus `search_from` must be between 1 and 5000.
  - `sort` (object)
    - `field` (string, required, enum: attributed_organization_name): The field to sort by.
    - `keyword` (string, required, enum: asc, desc): The sort direction.
  - `use_page_token` (boolean): Set to `true` in the first request to paginate the results with a page token.
Responses:
- 200: OK
  - `reply` (object)
    - `attributed_organizations` (array of object): The attributed organizations that match the request.
      - `attributed_organization_id` (string): The unique ID of the attributed organization.
      - `attributed_organization_name` (string, required): The name of the attributed organization.
      - `parent_id` (string): The ID of the parent attributed organization, if any.
    - `next_page_token` (string): The page token to pass in the next request when `use_page_token` is `true`.
    - `result_count` (integer, minimum 0): The number of attributed organizations returned in this response.
    - `total_count` (integer, minimum 0): The total number of attributed organizations that match the filters.
- 400: Bad Request. Invalid filter, sort, or pagination parameters.
  - `DefaultApiErrorResponse`
- 401: Unauthorized. An issue occurred during authentication.
  - `DefaultApiErrorResponse`
- 402: Unauthorized access. User does not have the required license type to run this API.
  - `DefaultApiErrorResponse`
- 403: Forbidden access. The provided API key does not have the required RBAC permissions to run this API.
  - `DefaultApiErrorResponse`
- 500: Internal Server Error.
  - `DefaultApiErrorResponse`

Schemas:
- `DefaultApiErrorResponse` (object)
  - `reply` (required): The query results upon error.
    - allOf:
      - `GenericReply`
    - (): The query results upon error.
- `GenericReply` (object)
  - `err_code` (string): HTTP response code.
  - `err_extra` (string): Additional information describing the error.
  - `err_msg` (string): Error message.
