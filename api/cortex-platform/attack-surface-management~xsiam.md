# Attack Surface Management
Applies to: XSIAM
Other versions: CLOUD `attack-surface-management.md`; XDR `attack-surface-management~xdr.md`
src: xsiam-api/cortex-platform/attack-surface-management

APIs for attack surface management

## Get External Service

> Get service details according to the service ID. You can send up to 20 IDs.\
> \
> \*\*Required license:\*\* Cortex XSIAM Premium. In Cortex XSIAM Enterprise and Cortex NG SIEM, requires the ASM add-on.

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
            - `issuerEmail` ()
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
> \
> \*\*Required license:\*\* Cortex XSIAM Premium. In Cortex XSIAM Enterprise and Cortex NG SIEM, requires the ASM add-on.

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

## Get all Internet Exposures

> Get a list of all your Internet exposure filtered by business units, externally detected providers, externally inferred CVEs, mac addresses, names, IP addresses, whether it has an XDR agent, whether it has active external services, and type.\
> \
> The maximum result limit is 500 assets.\
> \
> Note: You can send a request to retrieve either all or filtered results.\
> \
> \*\*Required license:\*\* Cortex XSIAM Premium. In Cortex XSIAM Enterprise and Cortex NG SIEM, requires the ASM add-on.

Server: `https://api-yourfqdn`

Tag `Attack surface management`

**POST** `/public_api/v1/assets/get_assets_internet_exposure` (post-public_api-v1-assets-get_assets_internet_exposure)
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Request body (application/json):
- `request_data` (object): A dictionary containing the API request fields. An empty dictionary returns all results.
  - `filters` (array of object): An array of filter fields.
    - `field` (string, required, enum: business_units, externally_detected_providers, externally_inferred_cves, mac_addresses, name, ip_address, has_xdr_agent, has_active_external_services, type): Identifies the assets field the filter is matching.
    - `operator` (string, required, enum: contains, not_contains, eq, neq, in): Identifies the comparison operator you want to use for this filter. Valid keywords and values are: `contains` / `not_contains` - `business_units`, `externally_detected_providers`, `externally_inferred_cves`, `mac_address`, `name`: String `eq` / `neq` - `name`, `ip_address`: String `in` - `has_xdr_agent`: List of strings. Permitted values are: `yes`, `no`, `unknown`, `n/a`. - `has_active_external_services`: List of strings. Permitted values are: `yes`, `no`, `unknown`. - `type`: List of strings. Permitted values are: `certificate`, `cloud_compute_instance`, `on_prem`, `domain`, `unassociated_responsive_ip`.
    - `value` (required): Value that this filter must match. Valid keywords: - `business_units`, `externally_detected_providers`, `externally_inferred_cves`, `mac_address`, `name`, `ip_address`: String - `has_xdr_agent`: List of strings. Permitted values are: `yes`, `no`, `unknown`, `n/a`. - `has_active_external_services`: List of strings. Permitted values are: `yes`, `no`, `unknown`. - `type`: List of strings. Permitted values are: `certificate`, `cloud_compute_instance`, `on_prem`, `domain`, `unassociated_responsive_ip`.
      - oneOf:
        - (array of string)
        - (string)
      - (): Value that this filter must match. Valid keywords: - `business_units`, `externally_detected_providers`, `externally_inferred_cves`, `mac_address`, `name`, `ip_address`: String - `has_xdr_agent`: List of strings. Permitted values are: `yes`, `no`, `unknown`, `n/a`. - `has_active_external_services`: List of strings. Permitted values are: `yes`, `no`, `unknown`. - `type`: List of strings. Permitted values are: `certificate`, `cloud_compute_instance`, `on_prem`, `domain`, `unassociated_responsive_ip`.
  - `search_from` (integer, default `0`): Represents the start offset index of results.
  - `search_to` (integer, default `500`): Represents the end offset index of results.
  - `sort` (object): Identifies the sort order for the result set.
    - `field` (string, required, default `name`, enum: name, first_observed, last_observed): The field you want to sort by. Case-sensitive.
    - `keyword` (string, required, default `ASC`, enum: ASC, DESC): Whether you want to sort in ascending or descending order.
Responses:
- 200: OK
  - `reply` (object)
    - `assets_internet_exposure` (array of object): A list of Internet exposure assets.
      - `agent_id` ()
      - `asm_ids` (array of string)
      - `asm_va_score` ()
      - `asset_type` (string)
      - `business_units` (array of string)
      - `certificate_algorithm` ()
      - `certificate_classifications` (array of object)
      - `certificate_issuer` ()
      - `cloud_id` ()
      - `cloud_provider` ()
      - `domain_resolves` (boolean)
      - `externally_detected_providers` (array of string)
      - `externally_inferred_cves` (array of object)
      - `first_observed` (integer)
      - `has_active_externally_services` (boolean)
      - `has_xdr_agent` (string)
      - `iot_category` ()
      - `iot_model` ()
      - `iot_profile` ()
      - `ip_ranges` (array of object)
      - `ips` (array of object)
      - `last_observed` (integer)
      - `mac_addresses` (array of object)
      - `management_status` (array of object)
      - `name` (string)
      - `operation_system` ()
      - `region` ()
      - `sensor` (array of string)
      - `service_type` (array of object)
    - `result_count` (integer): The number of Internet exposure assets actually returned as results.
    - `total_count` (integer, maximum 9999): Total number of possible results. Note: The `total_count` value is limited to 9,999. If the filter returns 10,000 results or more, the value will be 9,999, but you can still use paging until the data finishes.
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

## Get Internet Exposure

> Get Internet exposure asset details according to the asset ID. You can send up to 20 IDs.\
> \
> \*\*Required license:\*\* Cortex XSIAM Premium. In Cortex XSIAM Enterprise and Cortex NG SIEM, requires the ASM add-on.

Server: `https://api-yourfqdn`

Tag `Attack surface management`

**POST** `/public_api/v1/assets/get_asset_internet_exposure` (post-public_api-v1-assets-get_asset_internet_exposure)
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Request body (application/json):
- `request_data` (object): A dictionary containing the API request fields.
  - `asm_id_list` (array of string): Represents the asset ID for which you want to get the details.
Responses:
- 200: OK
  - JSON object containing the query result.
  - `reply` (object): Asset details according to the asset ID.
    - `details` (array of object)
      - `active_external_services_types` (array of object)
      - `active_service_ids` (array of object)
      - `all_service_ids` (array of string)
      - `asm_ids` (string)
      - `business_units` (array of string)
      - `certificate_algorithm` ()
      - `certificate_classifications` (array of object)
      - `certificate_issuer` ()
      - `created` (integer)
      - `details` (object)
        - `businessUnits` (array of object)
          - `name` (string)
        - `certificateDetails` ()
        - `dnsZone` ()
        - `domain` ()
        - `domainAssetType` ()
        - `domainDetails` ()
        - `inferredCvesObserved` (array of object)
        - `ip_ranges` (object)
          - `<ip_address>` (object)
            - `FIRST_IP` (string)
            - `IP_RANGE_ID` (string)
            - `LAST_IP` (string)
        - `isPaidLevelDomain` (boolean)
        - `latestSampledIp` ()
        - `providerDetails` (array of object)
          - `displayName` (string)
          - `name` (string)
        - `recentIps` (array of object)
        - `subdomainMetadata` ()
        - `topLevelAssetMapperDomain` ()
      - `domain` ()
      - `external_services` (array of object)
        - `activityStatus` (string)
        - `serviceKey` (string)
        - `serviceType` (string)
      - `externally_detected_providers` (array of string)
      - `externally_inferred_cves` (array of object)
      - `externally_inferred_vulnerability_score` ()
      - `first_observed` (integer)
      - `ips` (array of object)
      - `last_observed` (integer)
      - `name` (string)
      - `resolves` (boolean)
      - `type` (string)

## Get all External IP Address Ranges

> Get a list of all your Internet exposure filtered by business units and organization handles.\
> \
> The maximum result limit is 1000 ranges.\
> \
> Note: You can send a request to retrieve either \*\*all\*\* or \*\*filtered\*\* results.\
> \
> \*\*Required license:\*\* Cortex XSIAM Premium or Cortex XSIAM Enterprise Plus. In Cortex XSIAM Enterprise and Cortex NG SIEM, requires the ASM add-on.

Server: `https://api-yourfqdn`

Tag `Attack surface management`

**POST** `/public_api/v1/assets/get_external_ip_address_ranges` (post-public_api-v1-assets-get_external_ip_address_ranges)
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Request body (application/json):
- `request_data` (object): A dictionary containing the API request fields. An empty dictionary returns all results.
  - `filters` (array of object): Array of filter fields.
    - `field` (string, required, enum: business_units, organization_handles): Identifies the external IP ranges field the filter is matching.
    - `operator` (string, required, enum: contains, not_contains): Identifies the comparison operator you want to use for this filter.
    - `value` (string, required): Value that this filter must match.
  - `search_from` (integer, default `0`): Represents the start offset index of results.
  - `search_to` (integer, default `1000`): Represents the end offset index of results.
  - `sort` (object): Identifies the sort order for the result set.
    - `field` (string, required, default `first_ip`, enum: Id, first_ip, last_ip): Identifies the field you want to sort by. Case-sensitive.
    - `keyword` (string, required, default `DESC`, enum: ASC, DESC): Whether you want to sort in ascending (`ASC`) or descending (`DESC`) order. Case-sensitive.
Responses:
- 200: OK
  - `reply` (object)
    - `external_ip_address_ranges` (array of object): A list of external IP address ranges (list). Each IP address range is JSON.
      - `active_responsive_ips_count` (integer)
      - `business_units` (array of string)
      - `date_added` (integer)
      - `first_ip` (string)
      - `ips_count` (integer)
      - `last_ip` (string)
      - `organization_handles` (array of string)
      - `range_id` (string)
    - `result_count` (integer): The number of external IP ranges actually returned as result.
    - `total_count` (integer, maximum 9999): The total number of possible results, value is limited to 9,999. Note: `total_count` value is limited. If the filter returns 10,000 results or more, the value will be 9,999, but you still can use paging until the data is finished.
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

## Get External IP Address Range

> Get external IP address range details according to the range IDs. You can send up to 100 IDs.\
> \
> \*\*Required license:\*\* Cortex XSIAM Premium or Cortex XSIAM Enterprise Plus. In Cortex XSIAM Enterprise and Cortex NG SIEM, requires the ASM add-on.

Server: `https://api-yourfqdn`

Tag `Attack surface management`

**POST** `/public_api/v1/assets/get_external_ip_address_range` (post-public_api-v1-assets-get_external_ip_address_range)
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Request body (application/json):
- `request_data` (object): A dictionary containing the API request fields.
  - `range_id_list` (array of string): A list of strings representing the range ID for which you want to get the details.
Responses:
- 200: OK
  - `reply` (object)
    - `details` (array of object)
      - `active_responsive_ips_count` (integer)
      - `business_units` (array of string)
      - `date_added` (integer)
      - `details` (object)
        - `networkRecords` (array of object)
          - `firstIp` (string)
          - `handle` (string)
          - `lastChanged` (integer)
          - `lastIp` (string)
          - `name` (string)
          - `organizationRecords` (array of object)
            - `address` (string)
            - `dateAdded` (integer)
            - `email` (string)
            - `firstRegistered` (integer)
            - `formattedName` (string)
            - `handle` (string)
            - `kind` (string)
            - `lastChanged` (integer)
            - `org` (string)
            - `phone` (string)
            - `remarks` (string)
            - `roles` (array of string)
          - `remarks` (string)
          - `whoIsServer` (string)
      - `explainers` (array of object)
      - `first_ip` (string)
      - `ipaddress_version` (integer)
      - `ips_count` (integer)
      - `last_ip` (string)
      - `organization_handles` (array of string)
      - `range_id` (string)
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

## Get vulnerability tests

> Get a complete or filtered list of vulnerability tests. Results include details about each test, including the number of services confirmed vulnerable.\
> \
> \*\*Required license:\*\* Cortex XSIAM Premium or Cortex XSIAM Enterprise Plus. In Cortex XSIAM Enterprise and Cortex NG SIEM, requires the ASM add-on.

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
> To view vulnerability test results, use the \[Get All Services]\(https://app.gitbook.com/s/1ZrobAtcwfCDWAJAWeuj/cortex-platform/attack-surface-management#post-public\_api-v1-assets-get\_external\_services) or \[Get Service Details]\(https://app.gitbook.com/s/1ZrobAtcwfCDWAJAWeuj/cortex-platform/attack-surface-management#post-public\_api-v1-assets-get\_external\_service) endpoints.\
> \
> \*\*Required license:\*\* Cortex XSIAM Premium. In Cortex XSIAM Enterprise and Cortex NG SIEM, requires the Cortex Cloud Posture Management add-on.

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
> \*\*Required license:\*\* Cortex XSIAM Premium or Cortex XSIAM Enterprise Plus. In Cortex XSIAM Enterprise and Cortex NG SIEM, requires the ASM add-on.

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

## Get Website Details

> Get details about specific websites based on website IDs. You can submit up to 20 website IDs. \
> \
> \*\*Required license:\*\* Cortex XSIAM Premium or Cortex XSIAM Enterprise Plus. In Cortex XSIAM Enterprise and Cortex NG SIEM, requires the ASM add-on.

Server: `https://api-yourfqdn`

Tag `Attack surface management`

**POST** `/public_api/v1/assets/get_external_website` (post-public_api-v1-assets-get_external_website)
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Request body (application/json, required):
- `request_data` (object, required): A dictionary containing the API request fields.
  - `website_id_list` (array of string, minItems 1, maxItems 20): A list of website IDs representing the websites you want to get details for. Limit is 20 website IDs.
Responses:
- 200: OK
  - `reply` (object)
    - `details` (array of object)
      - `active_service_ids` (array of string)
      - `assets` (array of object)
        - `assetType` (string)
        - `id` (string)
        - `name` (string)
      - `details` (object)
        - `ips` (array of object)
          - `firstObserved` (integer)
          - `ip` (string)
          - `lastObserved` (integer)
        - `screenshots` (array of object)
          - `ip` (string)
          - `observed` (integer)
          - `size` (integer)
          - `url` (string)
      - `externally_inferred_cves` (array of string)
      - `externally_inferred_vulnerability_score` (integer)
      - `first_observed` (integer)
      - `forms` (array of object)
        - `action` (string)
        - `formDetails` (object)
          - `fields` (array of object)
            - `dataType` (string)
            - `maxLength` (integer)
            - `name` (string)
            - `required` (boolean)
        - `purpose` (string)
        - `url` (string)
      - `host` (string)
      - `http_type` (string)
      - `ips` (array of string)
      - `isNonConfiguredHost` (boolean)
      - `is_active` (string)
      - `last_observed` (integer)
      - `port` (integer)
      - `protocol` (string)
      - `provider_names` (array of string)
      - `rootPageHttpStatusCode` (string)
      - `security_assessments` (array of object)
        - `name` (string)
        - `priority` (integer)
        - `score` (integer)
        - `securityAssessmentDetails` (object)
          - `description` (string)
          - `pages` (array of object)
            - `elements` (array of object)
              - `name` (string)
              - `value` (string)
            - `message` (string)
            - `url` (string)
      - `site_categories` (array of string)
      - `tags` (array of string)
      - `technologies` (array of object)
        - `categoryIds` (array of integer)
        - `cpe` (string)
        - `id` (string)
        - `name` (string)
        - `technologyDetails` (object)
          - `confidence` (integer)
          - `evidence` (object)
            - `impliedBy` (array of string)
            - `patterns` (array of object)
              - `regex` (string)
              - `type` (string)
              - `value` (string)
          - `urls` (array of object)
            - `ip` (string)
            - `observed` (integer)
            - `url` (string)
        - `version` (string)
      - `technology_ids` (array of string)
      - `third_party_resources` (array of object)
        - `thirdPartyResourceDetails` (object)
          - `observed` (integer)
        - `type` (string)
        - `url` (string)
      - `website_id` (string)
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

## Get all Websites

> Get a complete or filtered list of your public-facing websites. \
> \
> \*\*Required license:\*\* Cortex XSIAM Premium or Cortex XSIAM Enterprise Plus. In Cortex XSIAM Enterprise and Cortex NG SIEM, requires the ASM add-on.

Server: `https://api-yourfqdn`

Tag `Attack surface management`

**POST** `/public_api/v1/assets/get_external_websites` (post-public_api-v1-assets-get_external_websites)
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Request body (application/json, required):
- `request_data` (object, required): A dictionary containing the API request fields. An empty dictionary returns all results.
  - `filters` (array of object): Array of filter fields. Each JSON object must contain a field, operator, and value.
    - `field` (string, enum: ips, technology_ids, http_type, is_active, provider_names, tags, active_service_ids, third_party_script_domains, host, authentication, site_categories, business_units_list): String that identifies the external service field the filter is matching. Filters are based on the following case-sensitive keywords:
    - `operator` (string, enum: in, contains, eq, neq, not_contains): String that identifies the comparison operator you want to use for this filter. Valid operator keywords and corresponding filter fields are: - **contains**/**not_contains** - used with `active_service_ids`, `authentication`, `host`, `provider_names`, `site_categories`, `technology_ids`, `third_party_script_domains` - **eq**/**ne** - used with `ips`, `host` - **in** - used with `is_active`, `http_type`, `tags`
    - `value` (): Value that the filter must match. The contents of this field will differ depending on the website field that you specified for this filter: - host - string - is_active - values are `yes` or `no` - technology_ids - list of strings - provider_names - string - site_categories - string - active_service_ids - list of strings - ips - list of strings - tags - list of strings - http_type - values are `http_only`, `http_redirects_to_https`, `https_only` - third_party_script_domains - list of strings - authentication - string - business_units_list - list of business unit names
      - oneOf:
        - (string)
        - (array of )
        - (boolean)
      - (): Value that the filter must match. The contents of this field will differ depending on the website field that you specified for this filter: - host - string - is_active - values are `yes` or `no` - technology_ids - list of strings - provider_names - string - site_categories - string - active_service_ids - list of strings - ips - list of strings - tags - list of strings - http_type - values are `http_only`, `http_redirects_to_https`, `https_only` - third_party_script_domains - list of strings - authentication - string - business_units_list - list of business unit names
  - `search_from` (integer, minimum 0, default `0`): An integer representing the start offset index of results Default value: 0
  - `search_to` (integer, minimum 0, default `500`): An integer representing the start offset index of results. Use this field to specify the number of results on a page when using page token pagination. Default value: 500
  - `sort` (object): Identifies the sort order for the result set. Values are case sensitive. The default sort is defined as `host` and `ASC`.
    - `field` (string, enum: first_observed, host, last_observed): Valid values are: - `host` - `first_observed` - `last_observed`
    - `keyword` (string, enum: ASC, asc, DESC, desc): Valid values are: - `ASC` - ascending order - `DESC` - descending order `ASC` is the default.
Responses:
- 200: OK
  - `reply` (object)
    - `result_count` (integer)
    - `total_count` (integer)
    - `websites` (array of object)
      - `active_service_ids` (array of string)
      - `authentication` (array of string)
      - `externally_inferred_cves` (array of string)
      - `externally_inferred_vulnerability_score` (integer)
      - `first_observed` (integer)
      - `host` (string)
      - `http_type` (string)
      - `ips` (array of string)
      - `isNonConfiguredHost` (boolean)
      - `is_active` (string)
      - `last_observed` (integer)
      - `port` (integer)
      - `protocol` (string)
      - `provider_names` (array of string)
      - `rootPageHttpStatusCode` (string)
      - `security_assessments` (array of object)
        - `name` (string)
        - `priority` (integer)
        - `score` (integer)
        - `securityAssessmentDetails` (object)
          - `description` (string)
          - `pages` (array of object)
            - `elements` (array of object)
              - `name` (string)
              - `value` (string)
            - `message` (string)
            - `url` (string)
      - `site_categories` (array of string)
      - `tags` (array of string)
      - `technology_ids` (array of string)
      - `third_party_script_domains` (array of string)
      - `website_id` (string)
- 400: Bad Request. Got an invalid JSON.
  - `reply`
- 401: Unauthorized access. An issue occurred during authentication. This can indicate an incorrect key, id, or other invalid authentication parameters.
  - `reply`
- 402: Unauthorized access. User does not have the required license type to run this API.
  - `reply`
- 403: Forbidden access. The provided API Key does not have the required RBAC permissions to run this API.
  - `reply`
- 422: Unprocessable Entity
  - `code` (integer): Error code
  - `errors` (object): Errors
  - `message` (string): Error message
  - `status` (string): Error name
- 500: Internal server error. A unified status for API communication type errors.
  - `reply`

[shared B0008]

## Get Websites Last Assessment

> Gets the time and status of the last update of websites data in Cortex. A status of "true" indicates the websites data update was successful.\
> \
> \*\*Required license:\*\* Cortex XSIAM Premium. In Cortex XSIAM Enterprise and Cortex NG SIEM, requires the ASM add-on.

Server: `https://api-yourfqdn`

Tag `Attack surface management`

**POST** `/public_api/v1/assets/get_external_websites/last_external_assessment` (post-public_api-v1-assets-get_external_websites-last_external_assessment)
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Request body (application/json, required):
- `request_data` (object, required): An empty dictionary returns the time and status of the last websites assessment.
Responses:
- 200: OK
  - `last_external_assessment` (object)
    - `status` (boolean): `True`: Updating website data succeeded. `False`: Updating website data failed.
    - `time` (string)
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

## Get all Attack Surface Rules

> Get all or a subset of attack surface rules. \
> \
> \*\*Required license:\*\* Cortex XSIAM Premium or Cortex XSIAM Enterprise Plus. In Cortex XSIAM Enterprise and Cortex NG SIEM, requires the ASM add-on.

Server: `https://api-yourfqdn`

Tag `Attack surface management`

**POST** `/public_api/v1/get_attack_surface_rules` (post-public_api-v1-get-attack-surface-rules)
Headers: `authorization` (string, required): api-key; `x-xdr-auth-id` (string, required): api-key-id
Request body (application/json, required):
- `GetAttackSurfaceRulesRequest`
Responses:
- 200: OK
  - `GetAttackSurfaceRulesResponse`
- 400: Bad Request. Got an invalid JSON.
  - `DefaultApiErrorResponse`
- 401: Unauthorized access. An issue occurred during authentication. This can indicate an incorrect key, id, or other invalid authentication parameters.
  - `DefaultApiErrorResponse`
- 402: Unauthorized access. User does not have the required license type to run this API.
  - `DefaultApiErrorResponse`
- 403: Forbidden access. The provided API Key does not have the required RBAC permissions to run this API.
  - `DefaultApiErrorResponse`
- 422: Unprocessable Entity
  - `Error`
- 500: Internal server error. A unified status for API communication type errors.
  - `DefaultApiErrorResponse`

Schemas:
- `GetAttackSurfaceRulesRequest` (object)
  - `request_data` (`GetAttackSurfaceRulesRequestData`, required)
- `GetAttackSurfaceRulesResponse` (object)
  - `reply` (`AttackSurfaceRulesPage`, required)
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
- `AttackSurfaceRule` (object)
  - `asm_alert_categories` (array of string, required)
  - `attack_surface_rule_id` (string, required)
  - `attack_surface_rule_name` (string, required)
  - `category` (string, required)
  - `created` (integer, required)
  - `description` (string, required)
  - `enabled_status` (string, required)
  - `knowledge_base_link` (string)
  - `modified` (integer, required)
  - `modified_by` (string)
  - `priority` (string, required)
  - `remediation_guidance` (string, required)
- `AttackSurfaceRulesFilter` (object)
  - `field` (string, enum: attack_surface_rule_id, category, priority, enabled_status, asm_alert_categories): Identifies the alert field the filter is matching. Filters are based on the following keywords: - enabled_status - category - priority - attack_surface_rule_id - asm_alert_categories
  - `operator` (string, enum: in): String that identifies the comparison operator you want to use for this filter. - in
  - `value` (): Value that this filter must match. The contents of this field will differ depending on the alert field that you specified for this filter
    - oneOf:
      - (string)
      - (array of string)
    - (): Value that this filter must match. The contents of this field will differ depending on the alert field that you specified for this filter
- `AttackSurfaceRulesPage` (object)
  - `attack_surface_rules` (array of `AttackSurfaceRule`, required)
  - `result_count` (integer, required, minimum 0)
  - `total_count` (integer, required, minimum 0)
- `GenericReply` (object)
  - `err_code` (string): HTTP response code.
  - `err_extra` (string): Additional information describing the error.
  - `err_msg` (string): Error message.
- `GetAttackSurfaceRulesRequestData` (object): (Required) A dictionary containing the API request fields.<br />An empty dictionary returns all results.
  - (Required) A dictionary containing the API request fields.<br />An empty dictionary returns all results.
  - `filters` (array of `AttackSurfaceRulesFilter`): Provides an array of filtered fields. Each JSON object can contain the following keywords: - field - operators - value
  - `search_from` (integer, minimum 0, default `0`): An integer representing the starting offset within the query result set from which you want attack surface rules returned
  - `search_to` (integer, minimum 0, default `500`): An integer representing the end offset within the result set after which you do not want attack surface rules returned. <br />Attack surface rules in the alerts list that are indexed higher than this value are not returned in the final results set.
  - `sort` (`GetAttackSurfaceRulesSort`)
- `GetAttackSurfaceRulesSort` (object): Identifies the sort order for the result set. By default, the sort is defined as created, DESC.
  - Identifies the sort order for the result set. By default, the sort is defined as created, DESC.
  - `field` (string, default `created`, enum: enabled_status, priority, category, attack_surface_rule_id, attack_surface_rule_name, created)
  - `keyword` (string, default `desc`, enum: ASC, asc, DESC, desc): Can either be ASC (ascending order) or DESC (descending order).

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
> \*\*Required license:\*\* Cortex XSIAM Premium. In Cortex XSIAM Enterprise and Cortex NG SIEM, requires the ASM add-on.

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
> \*\*Required license:\*\* Cortex XSIAM Premium or Cortex XSIAM Enterprise Plus. In Cortex XSIAM Enterprise and Cortex NG SIEM, requires the ASM add-on.

Server: `https://api-yourfqdn`

Tag `Attack surface management`

**POST** `/public_api/v1/asm_management/get_attributed_organizations` (post-public_api-v1-asm_management-get_attributed_organizations)
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Request body (application/json, required):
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
