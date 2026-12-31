# Cloud Security Policies
Applies to: XSIAM XDR CLOUD
src: xsiam-api/policies/cloud-security-policies, xdr-api/policies/cloud-security-policies, cortex-cloud-api/policies/cloud-security-policies

Manage security policies that define which rules apply to which assets.

## Create Cloud Security Policy

> Create a new cloud security policy.

Server: `/`

Tag `Cloud Security Policies`

**POST** `/public_api/v1/policy` (create_public_policy_public_api_v1_policy_post)
Request body (application/json, required):
- `PublicPolicyCreateRequest`
Responses:
- 201: Policy created successfully
  - `PolicyResponse`
- 400: Bad Request
  - `PolicyErrorResponse`
- 401: Unauthorized
- 403: Forbidden
- 404: Not Found
- 409: Conflict
- 422: Unprocessable Content
- 429: Too Many Requests
- 500: Internal Server Error
  - `PolicyErrorResponse`
- 502: Bad Gateway
- 503: Service Unavailable

Schemas:
- `PublicPolicyCreateRequest` (object)
  - `asset_matching_type` (`PublicAssetMatchingType`, required): Type of asset matching for the policy
  - `associated_asset_group_ids` (): List of asset group IDs, required if asset_matching_type is ASSET_GROUPS
    - anyOf:
      - (array of integer, maxItems 10)
      - (null)
    - (): List of asset group IDs, required if asset_matching_type is ASSET_GROUPS
  - `associated_cloud_account_ids` (): List of cloud account IDs associated with the policy
    - anyOf:
      - (array of string)
      - (null)
    - (): List of cloud account IDs associated with the policy
  - `associated_rule_filter` (): Rule filter for the policy, required if rule_matching_type is RULE_FILTER
    - anyOf:
      - `AndPredicate-Input`
      - `OrPredicate-Input`
      - (null)
    - (): Rule filter for the policy, required if rule_matching_type is RULE_FILTER
  - `associated_rule_ids` (): List of rule IDs, required if rule_matching_type is RULES
    - anyOf:
      - (array of string uuid, maxItems 500)
      - (null)
    - (): List of rule IDs, required if rule_matching_type is RULES
  - `description` (string, required): Description of the policy
  - `enabled` (boolean, default `true`): Whether the policy is enabled or not
  - `labels` (): Labels associated with the policy
    - anyOf:
      - (array of string)
      - (null)
    - (): Labels associated with the policy
  - `name` (string, required): Name of the policy
  - `rule_matching_type` (`PublicRuleMatchingType`, required): Type of rule matching for the policy
- `PolicyResponse` (object)
  - `asset_matching_type` (`AssetMatchingType-Output`, required): method of selecting the assets in scope for this policy
  - `associated_asset_group_ids` (): present if Asset Matching Type is `ASSET_GROUPS`
    - anyOf:
      - (array of integer)
      - (null)
    - (): present if Asset Matching Type is `ASSET_GROUPS`
  - `associated_cloud_account_ids` (): present if Asset Matching Type is `CLOUD_ACCOUNTS`
    - anyOf:
      - (array of string)
      - (null)
    - (): present if Asset Matching Type is `CLOUD_ACCOUNTS`
  - `associated_rule_filter` (): present if Rule Matching Type is `RULE_FILTER`
    - anyOf:
      - `AndPredicate-Output`
      - `OrPredicate-Output`
      - (null)
    - (): present if Rule Matching Type is `RULE_FILTER`
  - `associated_rule_ids` (): present if Rule Matching Type is `RULES`
    - anyOf:
      - (array of string uuid)
      - (null)
    - (): present if Rule Matching Type is `RULES`
  - `created_by` (string, required)
  - `creation_time` (integer, required): in Unix epoch milliseconds
  - `description` ()
    - anyOf:
      - (string)
      - (null)
  - `enabled` (boolean, required)
  - `id` (string uuid, required)
  - `labels` ()
    - anyOf:
      - (array of string)
      - (null)
  - `mode` (`PolicyMode`, required): whether the policy is built-in (`DEFAULT`) or user-created (`CUSTOM`)
  - `modification_time` (integer, required): in Unix epoch milliseconds
  - `modified_by` (string, required)
  - `name` (string, required)
  - `rule_matching_type` (`RuleMatchingType-Output`, required): method of selecting the applicable rules for this policy
- `PolicyErrorResponse` (object) ErrorResponse.
  - `err_msg` (string, required)
  - `metadata` ()
    - anyOf:
      - `ErrorMetadata`
      - (null)
- `AndPredicate-Input` (object) AndPredicate.
  - `AND` (array of , required)
    - anyOf:
      - `AndPredicate-Input`
      - `OrPredicate-Input`
      - `Filter`
- `AndPredicate-Output` (object) AndPredicate.
  - `AND` (array of , required)
    - anyOf:
      - `AndPredicate-Output`
      - `OrPredicate-Output`
      - `Filter`
- `AssetMatchingType-Output` (string, enum: ASSET_GROUPS, ALL_ASSETS, CLOUD_ACCOUNTS) AssetMatchingType.
  - (string, enum: ASSET_GROUPS, ALL_ASSETS, CLOUD_ACCOUNTS)
- `ErrorExtra` (object)
  - `field` (string, required)
  - `message` (string, required)
- `ErrorMetadata` (object)
  - `err_extra` ()
    - anyOf:
      - (array of `ErrorExtra`)
      - (null)
- `Filter` (object)
  - `SEARCH_FIELD` (string, required)
  - `SEARCH_TYPE` (`SearchType`, required)
  - `SEARCH_VALUE` (required)
    - anyOf:
      - (string)
      - (boolean)
      - (integer)
      - (array of string)
      - `Range`
      - `KeyValue`
- `KeyValue` (object)
  - `key` (string, required)
  - `value` (string, required)
- `OrPredicate-Input` (object) OrPredicate.
  - `OR` (array of , required)
    - anyOf:
      - `AndPredicate-Input`
      - `OrPredicate-Input`
      - `Filter`
- `OrPredicate-Output` (object) OrPredicate.
  - `OR` (array of , required)
    - anyOf:
      - `AndPredicate-Output`
      - `OrPredicate-Output`
      - `Filter`
- `PolicyMode` (string, enum: DEFAULT, CUSTOM)
  - (string, enum: DEFAULT, CUSTOM)
- `PublicAssetMatchingType` (string, enum: ALL_ASSETS, ASSET_GROUPS, CLOUD_ACCOUNTS) AssetMatchingType.
  - (string, enum: ALL_ASSETS, ASSET_GROUPS, CLOUD_ACCOUNTS)
- `PublicRuleMatchingType` (string, enum: ALL_RULES, RULES, RULE_FILTER) RuleMatchingType.
  - (string, enum: ALL_RULES, RULES, RULE_FILTER)
- `Range` (object)
  - `from` (integer, required)
  - `to` (integer, required)
- `RuleMatchingType-Output` (string, enum: RULE_FILTER, RULES, ALL_RULES) RuleMatchingType.
  - (string, enum: RULE_FILTER, RULES, ALL_RULES)
- `SearchType` (string, enum: CONTAINS, NCONTAINS, CONTAINS_IN_LIST, NOT_CONTAINS_IN_LIST, WILDCARD, WILDCARD_NOT, EQ, NEQ, IS_EMPTY, NIS_EMPTY, RANGE, IN, NIN, RELATIVE_TIMESTAMP, JSON_WILDCARD, JSON_WILDCARD_NOT, ARRAY_CONTAINS, ARRAY_NOT_CONTAINS)
  - (string, enum: CONTAINS, NCONTAINS, CONTAINS_IN_LIST, NOT_CONTAINS_IN_LIST, WILDCARD, WILDCARD_NOT, EQ, NEQ, IS_EMPTY, NIS_EMPTY, RANGE, IN, NIN, RELATIVE_TIMESTAMP, JSON_WILDCARD, JSON_WILDCARD_NOT, ARRAY_CONTAINS, ARRAY_NOT_CONTAINS)

## List Cloud Security Policies

> Get all cloud security policies.

Server: `/`

Tag `Cloud Security Policies`

**POST** `/public_api/v1/policy/search` (list_public_policies_public_api_v1_policy_search_post)
Request body (application/json, required):
- `PolicyListRequest`
Responses:
- 200: Successful Response
  - `PolicyListResponse`
- 400: Bad Request
  - `PolicyErrorResponse`
- 401: Unauthorized
- 403: Forbidden
- 404: Not Found
- 422: Unprocessable Content
- 429: Too Many Requests
- 500: Internal Server Error
  - `PolicyErrorResponse`
- 502: Bad Gateway
- 503: Service Unavailable

Schemas:
- `PolicyListRequest` (object)
  - `filter` (): Filter for policies
    - anyOf:
      - `AndPredicate-Input`
      - `OrPredicate-Input`
      - (null)
    - (): Filter for policies
  - `search_from` (integer, default `0`): Start index for pagination
  - `search_to` (integer, default `50`): End index for pagination
  - `sort` (array of `Sort`)
- `PolicyListResponse` (object) ViewDataResponse.
  - `data` (array of `PolicyResponse`, default `[]`)
  - `metadata` ()
    - anyOf:
      - `Metadata`
      - (null)
- `PolicyErrorResponse` (object) ErrorResponse.
  - `err_msg` (string, required)
  - `metadata` ()
    - anyOf:
      - `ErrorMetadata`
      - (null)
- `AndPredicate-Input` (object) AndPredicate.
  - `AND` (array of , required)
    - anyOf:
      - `AndPredicate-Input`
      - `OrPredicate-Input`
      - `Filter`
- `AndPredicate-Output` (object) AndPredicate.
  - `AND` (array of , required)
    - anyOf:
      - `AndPredicate-Output`
      - `OrPredicate-Output`
      - `Filter`
- `AssetMatchingType-Output` (string, enum: ASSET_GROUPS, ALL_ASSETS, CLOUD_ACCOUNTS) AssetMatchingType.
  - (string, enum: ASSET_GROUPS, ALL_ASSETS, CLOUD_ACCOUNTS)
- `ErrorExtra` (object)
  - `field` (string, required)
  - `message` (string, required)
- `ErrorMetadata` (object)
  - `err_extra` ()
    - anyOf:
      - (array of `ErrorExtra`)
      - (null)
- `Filter` (object)
  - `SEARCH_FIELD` (string, required)
  - `SEARCH_TYPE` (`SearchType`, required)
  - `SEARCH_VALUE` (required)
    - anyOf:
      - (string)
      - (boolean)
      - (integer)
      - (array of string)
      - `Range`
      - `KeyValue`
- `KeyValue` (object)
  - `key` (string, required)
  - `value` (string, required)
- `Metadata` (object)
  - `filter_count` (integer, required, minimum 0)
  - `total_count` (integer, required, minimum 0)
- `OrPredicate-Input` (object) OrPredicate.
  - `OR` (array of , required)
    - anyOf:
      - `AndPredicate-Input`
      - `OrPredicate-Input`
      - `Filter`
- `OrPredicate-Output` (object) OrPredicate.
  - `OR` (array of , required)
    - anyOf:
      - `AndPredicate-Output`
      - `OrPredicate-Output`
      - `Filter`
- `Order` (string, enum: ASC, DESC)
  - (string, enum: ASC, DESC)
- `PolicyMode` (string, enum: DEFAULT, CUSTOM)
  - (string, enum: DEFAULT, CUSTOM)
- `PolicyResponse` (object)
  - `asset_matching_type` (`AssetMatchingType-Output`, required): method of selecting the assets in scope for this policy
  - `associated_asset_group_ids` (): present if Asset Matching Type is `ASSET_GROUPS`
    - anyOf:
      - (array of integer)
      - (null)
    - (): present if Asset Matching Type is `ASSET_GROUPS`
  - `associated_cloud_account_ids` (): present if Asset Matching Type is `CLOUD_ACCOUNTS`
    - anyOf:
      - (array of string)
      - (null)
    - (): present if Asset Matching Type is `CLOUD_ACCOUNTS`
  - `associated_rule_filter` (): present if Rule Matching Type is `RULE_FILTER`
    - anyOf:
      - `AndPredicate-Output`
      - `OrPredicate-Output`
      - (null)
    - (): present if Rule Matching Type is `RULE_FILTER`
  - `associated_rule_ids` (): present if Rule Matching Type is `RULES`
    - anyOf:
      - (array of string uuid)
      - (null)
    - (): present if Rule Matching Type is `RULES`
  - `created_by` (string, required)
  - `creation_time` (integer, required): in Unix epoch milliseconds
  - `description` ()
    - anyOf:
      - (string)
      - (null)
  - `enabled` (boolean, required)
  - `id` (string uuid, required)
  - `labels` ()
    - anyOf:
      - (array of string)
      - (null)
  - `mode` (`PolicyMode`, required): whether the policy is built-in (`DEFAULT`) or user-created (`CUSTOM`)
  - `modification_time` (integer, required): in Unix epoch milliseconds
  - `modified_by` (string, required)
  - `name` (string, required)
  - `rule_matching_type` (`RuleMatchingType-Output`, required): method of selecting the applicable rules for this policy
- `Range` (object)
  - `from` (integer, required)
  - `to` (integer, required)
- `RuleMatchingType-Output` (string, enum: RULE_FILTER, RULES, ALL_RULES) RuleMatchingType.
  - (string, enum: RULE_FILTER, RULES, ALL_RULES)
- `SearchType` (string, enum: CONTAINS, NCONTAINS, CONTAINS_IN_LIST, NOT_CONTAINS_IN_LIST, WILDCARD, WILDCARD_NOT, EQ, NEQ, IS_EMPTY, NIS_EMPTY, RANGE, IN, NIN, RELATIVE_TIMESTAMP, JSON_WILDCARD, JSON_WILDCARD_NOT, ARRAY_CONTAINS, ARRAY_NOT_CONTAINS)
  - (string, enum: CONTAINS, NCONTAINS, CONTAINS_IN_LIST, NOT_CONTAINS_IN_LIST, WILDCARD, WILDCARD_NOT, EQ, NEQ, IS_EMPTY, NIS_EMPTY, RANGE, IN, NIN, RELATIVE_TIMESTAMP, JSON_WILDCARD, JSON_WILDCARD_NOT, ARRAY_CONTAINS, ARRAY_NOT_CONTAINS)
- `Sort` (object)
  - `FIELD` (string, required)
  - `ORDER` (`Order`, required)

## Get Cloud Security Policy

> Get a cloud security policy by ID.

Server: `/`

Tag `Cloud Security Policies`

**GET** `/public_api/v1/policy/{policy_id}` (get_public_policy_public_api_v1_policy__policy_id__get)
Path parameters: `policy_id` (string uuid, required)
Responses:
- 200: Successful Response
  - `PolicyResponse`
- 401: Unauthorized
- 403: Forbidden
- 404: Not Found
  - `PolicyErrorResponse`
- 422: Unprocessable Content
- 429: Too Many Requests
- 500: Internal Server Error
  - `PolicyErrorResponse`
- 502: Bad Gateway
- 503: Service Unavailable

Schemas:
- `PolicyResponse` (object)
  - `asset_matching_type` (`AssetMatchingType-Output`, required): method of selecting the assets in scope for this policy
  - `associated_asset_group_ids` (): present if Asset Matching Type is `ASSET_GROUPS`
    - anyOf:
      - (array of integer)
      - (null)
    - (): present if Asset Matching Type is `ASSET_GROUPS`
  - `associated_cloud_account_ids` (): present if Asset Matching Type is `CLOUD_ACCOUNTS`
    - anyOf:
      - (array of string)
      - (null)
    - (): present if Asset Matching Type is `CLOUD_ACCOUNTS`
  - `associated_rule_filter` (): present if Rule Matching Type is `RULE_FILTER`
    - anyOf:
      - `AndPredicate-Output`
      - `OrPredicate-Output`
      - (null)
    - (): present if Rule Matching Type is `RULE_FILTER`
  - `associated_rule_ids` (): present if Rule Matching Type is `RULES`
    - anyOf:
      - (array of string uuid)
      - (null)
    - (): present if Rule Matching Type is `RULES`
  - `created_by` (string, required)
  - `creation_time` (integer, required): in Unix epoch milliseconds
  - `description` ()
    - anyOf:
      - (string)
      - (null)
  - `enabled` (boolean, required)
  - `id` (string uuid, required)
  - `labels` ()
    - anyOf:
      - (array of string)
      - (null)
  - `mode` (`PolicyMode`, required): whether the policy is built-in (`DEFAULT`) or user-created (`CUSTOM`)
  - `modification_time` (integer, required): in Unix epoch milliseconds
  - `modified_by` (string, required)
  - `name` (string, required)
  - `rule_matching_type` (`RuleMatchingType-Output`, required): method of selecting the applicable rules for this policy
- `PolicyErrorResponse` (object) ErrorResponse.
  - `err_msg` (string, required)
  - `metadata` ()
    - anyOf:
      - `ErrorMetadata`
      - (null)
- `AndPredicate-Output` (object) AndPredicate.
  - `AND` (array of , required)
    - anyOf:
      - `AndPredicate-Output`
      - `OrPredicate-Output`
      - `Filter`
- `AssetMatchingType-Output` (string, enum: ASSET_GROUPS, ALL_ASSETS, CLOUD_ACCOUNTS) AssetMatchingType.
  - (string, enum: ASSET_GROUPS, ALL_ASSETS, CLOUD_ACCOUNTS)
- `ErrorExtra` (object)
  - `field` (string, required)
  - `message` (string, required)
- `ErrorMetadata` (object)
  - `err_extra` ()
    - anyOf:
      - (array of `ErrorExtra`)
      - (null)
- `Filter` (object)
  - `SEARCH_FIELD` (string, required)
  - `SEARCH_TYPE` (`SearchType`, required)
  - `SEARCH_VALUE` (required)
    - anyOf:
      - (string)
      - (boolean)
      - (integer)
      - (array of string)
      - `Range`
      - `KeyValue`
- `KeyValue` (object)
  - `key` (string, required)
  - `value` (string, required)
- `OrPredicate-Output` (object) OrPredicate.
  - `OR` (array of , required)
    - anyOf:
      - `AndPredicate-Output`
      - `OrPredicate-Output`
      - `Filter`
- `PolicyMode` (string, enum: DEFAULT, CUSTOM)
  - (string, enum: DEFAULT, CUSTOM)
- `Range` (object)
  - `from` (integer, required)
  - `to` (integer, required)
- `RuleMatchingType-Output` (string, enum: RULE_FILTER, RULES, ALL_RULES) RuleMatchingType.
  - (string, enum: RULE_FILTER, RULES, ALL_RULES)
- `SearchType` (string, enum: CONTAINS, NCONTAINS, CONTAINS_IN_LIST, NOT_CONTAINS_IN_LIST, WILDCARD, WILDCARD_NOT, EQ, NEQ, IS_EMPTY, NIS_EMPTY, RANGE, IN, NIN, RELATIVE_TIMESTAMP, JSON_WILDCARD, JSON_WILDCARD_NOT, ARRAY_CONTAINS, ARRAY_NOT_CONTAINS)
  - (string, enum: CONTAINS, NCONTAINS, CONTAINS_IN_LIST, NOT_CONTAINS_IN_LIST, WILDCARD, WILDCARD_NOT, EQ, NEQ, IS_EMPTY, NIS_EMPTY, RANGE, IN, NIN, RELATIVE_TIMESTAMP, JSON_WILDCARD, JSON_WILDCARD_NOT, ARRAY_CONTAINS, ARRAY_NOT_CONTAINS)

## Delete Cloud Security Policy

> Delete an existing cloud security policy by ID.

Server: `/`

Tag `Cloud Security Policies`

**DELETE** `/public_api/v1/policy/{policy_id}` (delete_public_policy_public_api_v1_policy__policy_id__delete)
Path parameters: `policy_id` (string uuid, required)
Responses:
- 204: Successful Response
- 400: Bad Request
  - `PolicyErrorResponse`
- 401: Unauthorized
- 403: Forbidden
  - `PolicyErrorResponse`
- 404: Not Found
  - `PolicyErrorResponse`
- 422: Unprocessable Content
- 429: Too Many Requests
- 500: Internal Server Error
  - `PolicyErrorResponse`
- 502: Bad Gateway
- 503: Service Unavailable

Schemas:
- `PolicyErrorResponse` (object) ErrorResponse.
  - `err_msg` (string, required)
  - `metadata` ()
    - anyOf:
      - `ErrorMetadata`
      - (null)
- `ErrorExtra` (object)
  - `field` (string, required)
  - `message` (string, required)
- `ErrorMetadata` (object)
  - `err_extra` ()
    - anyOf:
      - (array of `ErrorExtra`)
      - (null)

## Update Cloud Security Policy

> Modify an existing cloud security policy by ID.

Server: `/`

Tag `Cloud Security Policies`

**PATCH** `/public_api/v1/policy/{policy_id}` (update_public_policy_public_api_v1_policy__policy_id__patch)
Path parameters: `policy_id` (string uuid, required)
Request body (application/json, required):
- `PolicyModifyRequest`
Responses:
- 200: Successful Response
  - `PolicyResponse`
- 401: Unauthorized
- 403: Forbidden
  - `PolicyErrorResponse`
- 404: Not Found
  - `PolicyErrorResponse`
- 409: Conflict
- 422: Unprocessable Content
- 429: Too Many Requests
- 500: Internal Server Error
  - `PolicyErrorResponse`
- 502: Bad Gateway
- 503: Service Unavailable

Schemas:
- `PolicyModifyRequest` (object)
  - `asset_matching_type` (): method of selecting the assets in scope for this policy
    - anyOf:
      - `InternalAssetMatchingType`
      - (null)
    - (): method of selecting the assets in scope for this policy
  - `associated_asset_group_ids` (): required if Asset Matching Type is `ASSET_GROUPS`
    - anyOf:
      - (array of integer, maxItems 10)
      - (null)
    - (): required if Asset Matching Type is `ASSET_GROUPS`
  - `associated_cloud_account_ids` (): required if Asset Matching Type is `CLOUD_ACCOUNTS`
    - anyOf:
      - (array of string)
      - (null)
    - (): required if Asset Matching Type is `CLOUD_ACCOUNTS`
  - `associated_rule_filter` (): required if Rule Matching Type is `RULE_FILTER`
    - anyOf:
      - `AndPredicate-Input`
      - `OrPredicate-Input`
      - (null)
    - (): required if Rule Matching Type is `RULE_FILTER`
  - `associated_rule_ids` (): required if Rule Matching Type is `RULES`
    - anyOf:
      - (array of string uuid, maxItems 500)
      - (null)
    - (): required if Rule Matching Type is `RULES`
  - `description` ()
    - anyOf:
      - (string)
      - (null)
  - `enabled` ()
    - anyOf:
      - (boolean)
      - (null)
  - `labels` ()
    - anyOf:
      - (array of string)
      - (null)
  - `name` ()
    - anyOf:
      - (string)
      - (null)
  - `rule_matching_type` (): method of selecting the applicable rules for this policy
    - anyOf:
      - `InternalRuleMatchingType`
      - (null)
    - (): method of selecting the applicable rules for this policy
- `PolicyResponse` (object)
  - `asset_matching_type` (`AssetMatchingType-Output`, required): method of selecting the assets in scope for this policy
  - `associated_asset_group_ids` (): present if Asset Matching Type is `ASSET_GROUPS`
    - anyOf:
      - (array of integer)
      - (null)
    - (): present if Asset Matching Type is `ASSET_GROUPS`
  - `associated_cloud_account_ids` (): present if Asset Matching Type is `CLOUD_ACCOUNTS`
    - anyOf:
      - (array of string)
      - (null)
    - (): present if Asset Matching Type is `CLOUD_ACCOUNTS`
  - `associated_rule_filter` (): present if Rule Matching Type is `RULE_FILTER`
    - anyOf:
      - `AndPredicate-Output`
      - `OrPredicate-Output`
      - (null)
    - (): present if Rule Matching Type is `RULE_FILTER`
  - `associated_rule_ids` (): present if Rule Matching Type is `RULES`
    - anyOf:
      - (array of string uuid)
      - (null)
    - (): present if Rule Matching Type is `RULES`
  - `created_by` (string, required)
  - `creation_time` (integer, required): in Unix epoch milliseconds
  - `description` ()
    - anyOf:
      - (string)
      - (null)
  - `enabled` (boolean, required)
  - `id` (string uuid, required)
  - `labels` ()
    - anyOf:
      - (array of string)
      - (null)
  - `mode` (`PolicyMode`, required): whether the policy is built-in (`DEFAULT`) or user-created (`CUSTOM`)
  - `modification_time` (integer, required): in Unix epoch milliseconds
  - `modified_by` (string, required)
  - `name` (string, required)
  - `rule_matching_type` (`RuleMatchingType-Output`, required): method of selecting the applicable rules for this policy
- `PolicyErrorResponse` (object) ErrorResponse.
  - `err_msg` (string, required)
  - `metadata` ()
    - anyOf:
      - `ErrorMetadata`
      - (null)
- `AndPredicate-Input` (object) AndPredicate.
  - `AND` (array of , required)
    - anyOf:
      - `AndPredicate-Input`
      - `OrPredicate-Input`
      - `Filter`
- `AndPredicate-Output` (object) AndPredicate.
  - `AND` (array of , required)
    - anyOf:
      - `AndPredicate-Output`
      - `OrPredicate-Output`
      - `Filter`
- `AssetMatchingType-Output` (string, enum: ASSET_GROUPS, ALL_ASSETS, CLOUD_ACCOUNTS) AssetMatchingType.
  - (string, enum: ASSET_GROUPS, ALL_ASSETS, CLOUD_ACCOUNTS)
- `ErrorExtra` (object)
  - `field` (string, required)
  - `message` (string, required)
- `ErrorMetadata` (object)
  - `err_extra` ()
    - anyOf:
      - (array of `ErrorExtra`)
      - (null)
- `Filter` (object)
  - `SEARCH_FIELD` (string, required)
  - `SEARCH_TYPE` (`SearchType`, required)
  - `SEARCH_VALUE` (required)
    - anyOf:
      - (string)
      - (boolean)
      - (integer)
      - (array of string)
      - `Range`
      - `KeyValue`
- `InternalAssetMatchingType` (string, enum: ASSET_GROUPS, ALL_ASSETS, CLOUD_ACCOUNTS) AssetMatchingType.
  - (string, enum: ASSET_GROUPS, ALL_ASSETS, CLOUD_ACCOUNTS)
- `InternalRuleMatchingType` (string, enum: RULE_FILTER, RULES, ALL_RULES) RuleMatchingType.
  - (string, enum: RULE_FILTER, RULES, ALL_RULES)
- `KeyValue` (object)
  - `key` (string, required)
  - `value` (string, required)
- `OrPredicate-Input` (object) OrPredicate.
  - `OR` (array of , required)
    - anyOf:
      - `AndPredicate-Input`
      - `OrPredicate-Input`
      - `Filter`
- `OrPredicate-Output` (object) OrPredicate.
  - `OR` (array of , required)
    - anyOf:
      - `AndPredicate-Output`
      - `OrPredicate-Output`
      - `Filter`
- `PolicyMode` (string, enum: DEFAULT, CUSTOM)
  - (string, enum: DEFAULT, CUSTOM)
- `Range` (object)
  - `from` (integer, required)
  - `to` (integer, required)
- `RuleMatchingType-Output` (string, enum: RULE_FILTER, RULES, ALL_RULES) RuleMatchingType.
  - (string, enum: RULE_FILTER, RULES, ALL_RULES)
- `SearchType` (string, enum: CONTAINS, NCONTAINS, CONTAINS_IN_LIST, NOT_CONTAINS_IN_LIST, WILDCARD, WILDCARD_NOT, EQ, NEQ, IS_EMPTY, NIS_EMPTY, RANGE, IN, NIN, RELATIVE_TIMESTAMP, JSON_WILDCARD, JSON_WILDCARD_NOT, ARRAY_CONTAINS, ARRAY_NOT_CONTAINS)
  - (string, enum: CONTAINS, NCONTAINS, CONTAINS_IN_LIST, NOT_CONTAINS_IN_LIST, WILDCARD, WILDCARD_NOT, EQ, NEQ, IS_EMPTY, NIS_EMPTY, RANGE, IN, NIN, RELATIVE_TIMESTAMP, JSON_WILDCARD, JSON_WILDCARD_NOT, ARRAY_CONTAINS, ARRAY_NOT_CONTAINS)
