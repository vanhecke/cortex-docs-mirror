# Attack Surface Management
Applies to: CLOUD
Other versions: XDR `attack-surface-management~xdr.md`; XSIAM `attack-surface-management~xsiam.md`
src: cortex-cloud-api/cortex-platform/attack-surface-management

APIs for attack surface management

## Get External Service

> Get service details according to the service ID. You can send up to 20 IDs.\
>

Server: `https://api-yourfqdn`

Tag `Attack surface management`

**POST** `/public_api/v1/assets/get_external_service` (post-public_api-v1-assets-get_external_service)
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Request body (application/json):
- `request_data` (object, required): A dictionary containing the API request fields.
  - `service_id_list` (array of string): Represents the service ID you want to get details for.
Responses:
- 200: OK
  - `reply` (object): JSON object containing the query result.
    - `details` (array of object): Service details according to the service ID.
      - `active_classifications` (array of string)
      - `business_units` (array of string)
      - `details` (object)
        - `businessUnits` (array of object)
          - `name` (string)
        - `certificates` (array of object)
          - `activityStatus` (string)
          - `certificate` (object)
            - `formattedIssuerOrg` (string)
            - `issuer` (string)
            - `issuerAlternativeNames` (string)
            - `issuerCountry` (string)
            - `issuerEmail` (string)
            - `issuerLocality` (string)
            - `issuerName` (string)
            - `issuerOrg` (string)
            - `issuerOrgUnit` (string)
            - `issuerState` (string)
            - `md5Fingerprint` (string)
            - `publicKey` (string)
            - `publicKeyAlgorithm` (string)
            - `publicKeyBits` (integer)
            - `publicKeyModulus` (string)
            - `publicKeyRsaExponent` (integer)
            - `publicKeySpki` (string)
            - `serialNumber` (string)
            - `sha1Fingerprint` (string)
            - `sha256Fingerprint` (string)
            - `signatureAlgorithm` (string)
            - `subject` (string)
            - `subjectAlternativeNames` (string)
            - `subjectCountry` (string)
            - `subjectEmail` (string)
            - `subjectLocality` (string)
            - `subjectName` (string)
            - `subjectOrg` (string)
            - `subjectOrgUnit` (string)
            - `subjectState` (string)
            - `validNotAfter` (integer)
            - `validNotBefore` (integer)
            - `version` (string)
          - `firstObserved` (integer)
          - `lastObserved` (integer)
        - `classifications` (array of object)
          - `activityStatus` (string)
          - `firstObserved` (integer)
          - `lastObserved` (integer)
          - `name` (string)
          - `values` (array of object)
            - `firstObserved` (integer)
            - `jsonValue` (string)
            - `lastObserved` (integer)
        - `domains` (array of object)
        - `enrichedObservationSource` (string)
        - `inferredCvesObserved` (array of object)
        - `ip_ranges` (object)
        - `ips` (array of object)
          - `activityStatus` (string)
          - `firstObserved` (integer)
          - `geolocation` (object)
            - `city` (string)
            - `countryCode` (string)
            - `latitude` (integer)
            - `longitude` (integer)
            - `regionCode` (string)
            - `timeZone` (integer)
          - `ip` (string)
          - `lastObserved` (integer)
          - `protocol` (string)
          - `provider` (string)
        - `providerDetails` (array of object)
          - `firstObserved` (integer)
          - `lastObserved` (integer)
          - `name` (string)
        - `serviceKey` (string)
        - `serviceKeyType` (string)
        - `tlsVersions` (array of object)
          - `activityStatus` (string)
          - `cipherSuite` (string)
          - `firstObserved` (integer)
          - `lastObserved` (integer)
          - `tlsVersion` (string)
      - `discovery_type` (string)
      - `domain` (array of object)
      - `externally_detected_providers` (array of string)
      - `externally_inferred_cves` (array of object)
      - `externally_inferred_vulnerability_score` (object)
      - `first_observed` (integer)
      - `inactive_classifications` (array of object)
      - `ip_address` (array of string)
      - `is_active` (string)
      - `last_observed` (integer)
      - `port` (integer)
      - `protocol` (string)
      - `service_id` (string)
      - `service_name` (string)
      - `service_type` (string)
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

## Get All Services

> Get a complete or filtered list of all your external services.\
> \
> The maximum result limit is 500.\
>

Server: `https://api-yourfqdn`

Tag `Attack surface management`

**POST** `/public_api/v1/assets/get_external_services` (post-public_api-v1-assets-get_external_services)
Headers: `authorization` (string, required): api-key; `x-xdr-auth-id` (string, required): api-key-id
Request body (application/json):
- `request_data` (object, required)
  - `filters` (object): An array of filter fields.
    - `field` (string, enum: active_classifications, business_units_list, discovery_type, domain, externally_detected_providers, externally_inferred_cves, inactive_classifications, ip_address, ipv6_address, is_active, protocol, service_name, service_type, service_type_list, tags): String that identifies the service field the filter is matching. Filters are based on the following case-sensitive keywords: - active_classifications - business_units_list - discovery_type - domain - externally_detected_providers - externally_inferred_cves - inactive_classifications - ip_address - ipv6_address - is_active - protocol - service_name - service_type - service_type_list - tags
    - `operator` (string, enum: contains, not_contains, eq, neq, in): String that identifies the comparison operator you want to use for this filter. Valid keywords and values are: - **contains** / **not_contains**— use with `externally_detected_providers`, `domain`, `externally_inferred_cves`, `active_classifications`, `inactive_classifications`, service_name, `service_type`, `protocol` - **eq** / **neq**— use with `service_name`, `service_type`, `protocol`, `ip_address` - **in** — use with `is_active`, `discovery_type`, `business_units_list`, `tags`
    - `value` (): Value that this filter must match. The contents of this field will differ depending on the services field that you specified for this filter: - active_classifications — String - business_units_list — String or list of strings in the format "BU name" or "BU:BU name", for example “Acme & Co, Inc.” or “BU:Acme & Co, Inc.” - discovery_type — String. Values are: `colocated_on_ip`, `directly_discovered`, `unknown`. - domain — String - externally_detected_providers — String - externally_inferred_cves — String - inactive_classifications — String - ip_address — String - ipv6_address— String - is_active — String. Values are:`yes`, `no` - protocol — string - service_name — String - service_type — String - service_type_list — String - tags — List of strings indicating the tags to filter on in the format `"tag-family:tag-name"`, for example `"AR:registered to you"`.
      - oneOf:
        - (string)
        - (array of string)
      - (): Value that this filter must match. The contents of this field will differ depending on the services field that you specified for this filter: - active_classifications — String - business_units_list — String or list of strings in the format "BU name" or "BU:BU name", for example “Acme & Co, Inc.” or “BU:Acme & Co, Inc.” - discovery_type — String. Values are: `colocated_on_ip`, `directly_discovered`, `unknown`. - domain — String - externally_detected_providers — String - externally_inferred_cves — String - inactive_classifications — String - ip_address — String - ipv6_address— String - is_active — String. Values are:`yes`, `no` - protocol — string - service_name — String - service_type — String - service_type_list — String - tags — List of strings indicating the tags to filter on in the format `"tag-family:tag-name"`, for example `"AR:registered to you"`.
  - `search_from` (integer, default `0`): An integer representing the start offset index of results.
  - `search_to` (integer, default `5000`): An integer representing the start offset index of results. Use this field to specify the number of results on a page when using page token pagination.
  - `sort` (object): Identifies the sort order for the result set.
    - `field` (string): Values are: - service_name - first_observed - last_observed By default, case-sensitive, sort is defined as service_name.
    - `keyword` (string): Can be either ASC (ascending order) or DESC (descending order). Default is ASC. Values are case sensitive.
  - `vulnerability_test_results` (boolean, enum: true): Use this field with the value `true` to get vulnerability test results for the last 14 days for each service. Using this field will slow down the endpoint.
Responses:
- 200: OK
  - `reply` (object)
    - `external_services` (array of object)
      - `active_classifications` (array of string)
      - `business_units` (array of string)
      - `cloud_management_status` (string)
      - `discovery_type` (string)
      - `domain` (array of string)
      - `externally_detected_providers` (array of string)
      - `externally_inferred_cves` (array of object)
      - `externally_inferred_vulnerability_score` (string)
      - `first_observed` (integer)
      - `inactive_classifications` (array of string)
      - `inferred_cves_observed` (array of object)
      - `ip_address` (array of string)
      - `is_active` (string)
      - `last_observed` (integer)
      - `port` (integer)
      - `protocol` (string)
      - `service_id` (string)
      - `service_name` (string)
      - `service_type` (string)
      - `tls_versions` (array of object)
    - `result_count` (integer)
    - `total_count` (integer)
- 400: Bad Request. Got invalid JSON.
  - `reply`
- 401: Unauthorized access. An issue occurred during authentication. This can indicate an incorrect key, id, or other invalid authentication parameters.
- 402: Unauthorized access. User does not have the required license type to run this API.
  - `reply`
- 403: Forbidden access. The provided API Key does not have the required RBAC permissions to run this API.
  - `reply`
- 500: Internal server error. A unified status for API communication type errors.
  - `reply`

[shared B0008]

## Get vulnerability tests

> Get a complete or filtered list of vulnerability tests. Results include details about each test, including the number of services confirmed vulnerable.\
>

Server: `https://api-yourfqdn`

Tag `Attack surface management`

**POST** `/public_api/v1/assets/get_vulnerability_tests` (post-public_api-v1-assets-get_vulnerability_tests)
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Request body (application/json):
- `request_data` (object, required)
  - `filters` (array of object): An array of filter fields.
    - `field` (string, enum: name, status, vulnerability_ids, description, affected_software, cwe_ids, vendor_names, severity_score, epss_score, count_vulnerable_services): Identifies the field the filter will match on.
    - `operator` (string): Identifies the comparison operator to use for this filter. The following list shows which operator can be used for each filter field: - `name`: contains, eq, neq - `status`: eq - `vulnerability_ids`: contains, not_contains - `description`: contains - `affected_software`: contains, not_contains - `cwe_ids`: contains, not_contains - `vendor_names`: contains, not_contains - `severity_score`: eq, neq, gte, lte - `epss_score`: eq, neq, gte, lte - `count_vulnerable_services`: eq, neq, gte, lte
    - `value` (string): Value depends on the filter field used. - `name`: string e.g. apache - `status`: Enabled, Disabled - `vulnerability_ids`: strings in the form of CVE IDs, such as CVE-1, CVE-2 - `description`: string e.g. apache - `affected_software`: strings - `cwe_ids`: strings in the form of CWE IDs such as CWE-20 - `vendor_names`: strings such as Cisco, Siemens - `severity_score`: numbers, such as 2, 3.5 - `epss_score`: numbers, such as 2, 3.5 - `count_vulnerable_services`: integers, such as 1,2,5
Responses:
- 200: OK
  - `reply` (object)
    - `result_count` (integer)
    - `total_count` (integer)
    - `vulnerability_tests` (array of object)
      - `affected_software` (array of object)
        - `NAME` (string)
        - `PRODUCT` (string)
        - `VENDOR` (string)
        - `VERSION` (string)
        - `VERSION_END_EXCLUDING` (string)
        - `VERSION_END_INCLUDING` (integer)
        - `VERSION_START_EXCLUDING` (integer)
        - `VERSION_START_INCLUDING` (integer)
      - `count_vulnerable_services` (integer)
      - `created` (integer)
      - `cwe_ids` (array of string)
      - `description` (string)
      - `epss_score` (number)
      - `first_published` (integer)
      - `id` (string)
      - `name` (string)
      - `references` (array of string)
      - `remediation_guidance` (string)
      - `severity_score` (number)
      - `status` (string)
      - `vendor_names` (array of string)
      - `vulnerability_ids` (array of string)

## Bulk Update Vulnerability Tests

> Enable or disable vulnerability tests.\
> \
> To view vulnerability test results, use the \[Get All Services]\(https://app.gitbook.com/s/ZuJbX2x7VQJhNovscCwE/cortex-platform/attack-surface-management#post-public\_api-v1-assets-get\_external\_services) or \[Get Service Details]\(https://app.gitbook.com/s/ZuJbX2x7VQJhNovscCwE/cortex-platform/attack-surface-management#post-public\_api-v1-assets-get\_external\_service) endpoints.\
>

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
> \*\*Required license:\*\* Cortex Cloud Runtime Security or Cortex Cloud Posture Management, with the ASM add-on.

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
> \*\*Required license:\*\* Cortex Cloud Runtime Security or Cortex Cloud Posture Management, with the ASM add-on.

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
  - `message` (string): Error message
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
> \*\*Required license:\*\* Cortex Cloud Runtime Security or Cortex Cloud Posture Management, with the ASM add-on.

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
