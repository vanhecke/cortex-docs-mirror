# BIOCs
Applies to: XSIAM XDR CLOUD
src: xsiam-api/cortex-platform/biocs, xdr-api/cortex-platform/biocs, cortex-cloud-api/cortex-platform/biocs

APIs for managing BIOCs

## Get BIOCs

> Return a list of BIOCs. You can return all BIOCs or filter results. You can also return extended results with all details included.- The response is concatenated using AND condition (OR is not supported).> \
> \- The maximum result set size is >100.> \
> \- Offset is the zero-based number of incidents from the start of the result set.> \
>> \
> You must have \*\*Rules Edit\*\* permissions to run this endpoint.>

Server: `https://api-yourfqdn`

Tag `BIOCs`

**POST** `/public_api/v1/bioc/get` (post-public_api-v1-bioc-get)
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Request body (application/json):
- `request_data` (object, required)
  - `extended_view` (boolean)
  - `filters` (array of object): An array of filter fields.
    - `field` (enum: name, severity, type, is_xql, comment, status, indicator, mitre_technique_id_and_name, mitre_tactic_id_and_name): Identifies the BIOC field the filter is matching. Filters are based on the following keywords: - `name`: BIOC name. - `severity`: BIOC severity level. - `type`: BIOC type. - `is_xql`: Whether or not the BIOC is XQL. - `comment`: Comment. - `status`: BIOC status. - `indicator`: Indicator. - `mitre_technique_id_and_name`: MITRE technique ID and name. - `mitre_tactic_id_and_name`: MITRE tactic ID and name.
    - `operator` (enum: EQ, NEQ, IN, GTE, LTE): Identifies the comparison operator you want to use for this filter. Valid keywords are: `EQ` / `NEQ` - `name`: String - `severity`: String - `type`: String - `is_xql`: Boolean - `comment`: String - `status`: String - `indicator`: String `IN` - `mitre_technique_id_and_name`: List of strings - `mitre_tactic_id_and_name`: List of strings
    - `value` (): Value that this filter must match. The contents of this field will differ depending on the IOC field that you specified for this filter: - `name`, `comment`: String. - `severity`: String, can be one of the following: `SEV_010_INFO`, `SEV_020_LOW`, `SEV_030_MEDIUM`, `SEV_040_HIGH` - `type`: String, can be one of the following: `other`, `persistence`, `evasion`, `tampering`, `file_type_obfuscation`, `privilege_escalation`, `credential_access`, `lateral_movement`, `execution`, `collection`, `exfiltration`, `infiltration`, `dropper`, `file_privilege_manipulation`, `reconnaissance`, `discovery`. - `is_xql`: Boolean: `true` or `false`. - `status`: String, can be one of the following: `enabled`, `disabled`. - `indicator`: String or dictionary in the format you wrote it. - `mitre_technique_id_and_name`: List of strings. - `mitre_tactic_id_and_name`: List of strings.
  - `search_from` (integer): Integer representing the starting offset within the query result set from which you want BIOCs returned. BIOCs are returned as a zero-based list. Any BIOC indexed less than this value is not returned in the final result set and defaults to zero.
  - `search_to` (integer): Integer representing the end offset within the result set after which you do not want BIOCs returned. BIOCs in the BIOC list that are indexed higher than this value are not returned in the final results set. Defaults to >100, which returns all BIOCs to the end of the list.
Responses:
- 200: OK
  - `objects` (array of object)
    - `comment` (string)
    - `indicator` (object)
      - `investigation` (object)
        - `PROCESS_EXECUTION_EVENT` (object)
          - `filter` (object)
            - `AND` (array of object)
              - `EXTRA_FIELDS` (array of object)
              - `SEARCH_FIELD` (string)
              - `SEARCH_TYPE` (string)
              - `SEARCH_VALUE` (string)
              - `isExtended` (boolean)
      - `investigationType` (string)
      - `runOnCGO` (boolean)
    - `is_xql` (boolean)
    - `mitre_tactic_id_and_name` (array of string)
    - `mitre_technique_id_and_name` (array of string)
    - `name` (string)
    - `rule_id` (integer)
    - `severity` (string)
    - `status` (string)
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

[shared B0008]

## Insert or update BIOCs

> Insert new BIOCs or update existing BIOCs.\
> \
> \*\*Note:\*\* The BIOC \`rule\_id\` is tenant specific and can't be used across tenants. Inserting BIOCs with the same \`rule\_id\` as an existing BIOC on that tenant will overwrite the existing BIOC.\
> \
> Requires the granular RBAC permission for this feature.

Server: `https://api-yourfqdn`

Tag `BIOCs`

**POST** `/public_api/v1/bioc/insert` (post-public_api-v1-bioc-insert)
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Request body (application/json):
- `request_data` (array of object, required)
  - `comment` (string)
  - `indicator` (object)
    - (any key: )
  - `is_xql` (boolean)
  - `mitre_tactic_id_and_name` (array of string)
  - `mitre_technique_id_and_name` (array of string)
  - `name` (string): BIOC name.
  - `rule_id` (integer)
  - `severity` (enum: SEV_010_INFO, SEV_020_LOW, SEV_030_MEDIUM, SEV_040_HIGH): BIOC severity.
  - `status` (enum: enabled, disabled): BIOC status.
  - `type` (enum: OTHER, PERSISTENCE, EVASION, TAMPERING, FILE_TYPE_OBFUSCATION, PRIVILEGE_ESCALATION, CREDENTIAL_ACCESS, LATERAL_MOVEMENT, EXECUTION, COLLECTION, EXFILTRATION, INFILTRATION, DROPPER, FILE_PRIVILEGE_MANIPULATION, RECONNAISSANCE, DISCOVERY): BIOC type.
Responses:
- 200: OK
  - `added_objects` (array of object): List of BIOC objects added.
    - `id` (integer)
    - `status` (string)
  - `errors` (array of string): A list of errors.
  - `updated_objects` (array of object): List of BIOC objects updated.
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

## Delete BIOCs

> Delete BIOCs selected by filter.\
> \
> Requires the granular RBAC permission for this feature.

Server: `https://api-yourfqdn`

Tag `BIOCs`

**POST** `/public_api/v1/bioc/delete` (post-public_api-v1-bioc-delete)
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Request body (application/json):
- `request_data` (object, required)
  - `filters` (array of object): An array of filter fields.
    - `field` (string, enum: name, severity, type, is_xql, comment, status, indicator, mitre_technique_id_and_name, mitre_tactic_id_and_name): Identifies the BIOC field the filter is matching. Filters are based on the following keywords: - `name`: BIOC name. - `severity`: BIOC severity level. - `type`: BIOC type. - `is_xql`: Whether or not the BIOC is XQL. - `comment`: Comment. - `status`: BIOC status. - `indicator`: Indicator. - `mitre_technique_id_and_name`: MITRE technique ID and name. - `mitre_tactic_id_and_name`: MITRE tactic ID and name.
    - `operator` (string, enum: EQ, NEQ, IN, GTE, LTE): Identifies the comparison operator you want to use for this filter. Valid keywords are: `EQ` / `NEQ` - `name`: String - `severity`: String - `type`: String - `is_xql`: Boolean - `comment`: String - `status`: String - `indicator`: String `IN` - `mitre_technique_id_and_name`: List of strings - `mitre_tactic_id_and_name`: List of strings
    - `value` (): Value that this filter must match. The contents of this field will differ depending on the IOC field that you specified for this filter: - `name`, `comment`: String. - `severity`: String, can be one of the following: `SEV_010_INFO`, `SEV_020_LOW`, `SEV_030_MEDIUM`, `SEV_040_HIGH` - `type`: String, can be one of the following: `other`, `persistence`, `evasion`, `tampering`, `file_type_obfuscation`, `privilege_escalation`, `credential_access`, `lateral_movement`, `execution`, `collection`, `exfiltration`, `infiltration`, `dropper`, `file_privilege_manipulation`, `reconnaissance`, `discovery`. - `is_xql`: Boolean: `true` or `false`. - `status`: String, can be one of the following: `enabled`, `disabled`. - `indicator`: String or dictionary in the format you wrote it. - `mitre_technique_id_and_name`: List of strings. - `mitre_tactic_id_and_name`: List of strings.
Responses:
- 200: OK
  - `objects` (array of integer)
  - `objects_count` (integer): Number of BIOC objects deleted.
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
