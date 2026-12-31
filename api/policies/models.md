# Models
Applies to: XSIAM XDR CLOUD
src: xsiam-api/policies/models, xdr-api/policies/models, cortex-cloud-api/policies/models

## The AndPredicate-Input object

Schemas:
- `AndPredicate-Input` (object) AndPredicate.
  - `AND` (array of , required)
    - anyOf:
      - `AndPredicate-Input`
      - `OrPredicate-Input`
      - `Filter`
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
- `Range` (object)
  - `from` (integer, required)
  - `to` (integer, required)
- `SearchType` (string, enum: CONTAINS, NCONTAINS, CONTAINS_IN_LIST, NOT_CONTAINS_IN_LIST, WILDCARD, WILDCARD_NOT, EQ, NEQ, IS_EMPTY, NIS_EMPTY, RANGE, IN, NIN, RELATIVE_TIMESTAMP, JSON_WILDCARD, JSON_WILDCARD_NOT, ARRAY_CONTAINS, ARRAY_NOT_CONTAINS)
  - (string, enum: CONTAINS, NCONTAINS, CONTAINS_IN_LIST, NOT_CONTAINS_IN_LIST, WILDCARD, WILDCARD_NOT, EQ, NEQ, IS_EMPTY, NIS_EMPTY, RANGE, IN, NIN, RELATIVE_TIMESTAMP, JSON_WILDCARD, JSON_WILDCARD_NOT, ARRAY_CONTAINS, ARRAY_NOT_CONTAINS)

## The AndPredicate-Output object

Schemas:
- `AndPredicate-Output` (object) AndPredicate.
  - `AND` (array of , required)
    - anyOf:
      - `AndPredicate-Output`
      - `OrPredicate-Output`
      - `Filter`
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
- `Range` (object)
  - `from` (integer, required)
  - `to` (integer, required)
- `SearchType` (string, enum: CONTAINS, NCONTAINS, CONTAINS_IN_LIST, NOT_CONTAINS_IN_LIST, WILDCARD, WILDCARD_NOT, EQ, NEQ, IS_EMPTY, NIS_EMPTY, RANGE, IN, NIN, RELATIVE_TIMESTAMP, JSON_WILDCARD, JSON_WILDCARD_NOT, ARRAY_CONTAINS, ARRAY_NOT_CONTAINS)
  - (string, enum: CONTAINS, NCONTAINS, CONTAINS_IN_LIST, NOT_CONTAINS_IN_LIST, WILDCARD, WILDCARD_NOT, EQ, NEQ, IS_EMPTY, NIS_EMPTY, RANGE, IN, NIN, RELATIVE_TIMESTAMP, JSON_WILDCARD, JSON_WILDCARD_NOT, ARRAY_CONTAINS, ARRAY_NOT_CONTAINS)

## The AssetMatchingType-Output object

Schemas:
- `AssetMatchingType-Output` (string, enum: ASSET_GROUPS, ALL_ASSETS, CLOUD_ACCOUNTS) AssetMatchingType.
  - (string, enum: ASSET_GROUPS, ALL_ASSETS, CLOUD_ACCOUNTS)

## The ErrorExtra object

Schemas:
- `ErrorExtra` (object)
  - `field` (string, required)
  - `message` (string, required)

## The ErrorMetadata object

Schemas:
- `ErrorExtra` (object)
  - `field` (string, required)
  - `message` (string, required)
- `ErrorMetadata` (object)
  - `err_extra` ()
    - anyOf:
      - (array of `ErrorExtra`)
      - (null)

## The Filter object

Schemas:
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
- `Range` (object)
  - `from` (integer, required)
  - `to` (integer, required)
- `SearchType` (string, enum: CONTAINS, NCONTAINS, CONTAINS_IN_LIST, NOT_CONTAINS_IN_LIST, WILDCARD, WILDCARD_NOT, EQ, NEQ, IS_EMPTY, NIS_EMPTY, RANGE, IN, NIN, RELATIVE_TIMESTAMP, JSON_WILDCARD, JSON_WILDCARD_NOT, ARRAY_CONTAINS, ARRAY_NOT_CONTAINS)
  - (string, enum: CONTAINS, NCONTAINS, CONTAINS_IN_LIST, NOT_CONTAINS_IN_LIST, WILDCARD, WILDCARD_NOT, EQ, NEQ, IS_EMPTY, NIS_EMPTY, RANGE, IN, NIN, RELATIVE_TIMESTAMP, JSON_WILDCARD, JSON_WILDCARD_NOT, ARRAY_CONTAINS, ARRAY_NOT_CONTAINS)

## The KeyValue object

Schemas:
- `KeyValue` (object)
  - `key` (string, required)
  - `value` (string, required)

## The Metadata object

Schemas:
- `Metadata` (object)
  - `filter_count` (integer, required, minimum 0)
  - `total_count` (integer, required, minimum 0)

## The OrPredicate-Input object

Schemas:
- `AndPredicate-Input` (object) AndPredicate.
  - `AND` (array of , required)
    - anyOf:
      - `AndPredicate-Input`
      - `OrPredicate-Input`
      - `Filter`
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
- `Range` (object)
  - `from` (integer, required)
  - `to` (integer, required)
- `SearchType` (string, enum: CONTAINS, NCONTAINS, CONTAINS_IN_LIST, NOT_CONTAINS_IN_LIST, WILDCARD, WILDCARD_NOT, EQ, NEQ, IS_EMPTY, NIS_EMPTY, RANGE, IN, NIN, RELATIVE_TIMESTAMP, JSON_WILDCARD, JSON_WILDCARD_NOT, ARRAY_CONTAINS, ARRAY_NOT_CONTAINS)
  - (string, enum: CONTAINS, NCONTAINS, CONTAINS_IN_LIST, NOT_CONTAINS_IN_LIST, WILDCARD, WILDCARD_NOT, EQ, NEQ, IS_EMPTY, NIS_EMPTY, RANGE, IN, NIN, RELATIVE_TIMESTAMP, JSON_WILDCARD, JSON_WILDCARD_NOT, ARRAY_CONTAINS, ARRAY_NOT_CONTAINS)

## The OrPredicate-Output object

Schemas:
- `AndPredicate-Output` (object) AndPredicate.
  - `AND` (array of , required)
    - anyOf:
      - `AndPredicate-Output`
      - `OrPredicate-Output`
      - `Filter`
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
- `Range` (object)
  - `from` (integer, required)
  - `to` (integer, required)
- `SearchType` (string, enum: CONTAINS, NCONTAINS, CONTAINS_IN_LIST, NOT_CONTAINS_IN_LIST, WILDCARD, WILDCARD_NOT, EQ, NEQ, IS_EMPTY, NIS_EMPTY, RANGE, IN, NIN, RELATIVE_TIMESTAMP, JSON_WILDCARD, JSON_WILDCARD_NOT, ARRAY_CONTAINS, ARRAY_NOT_CONTAINS)
  - (string, enum: CONTAINS, NCONTAINS, CONTAINS_IN_LIST, NOT_CONTAINS_IN_LIST, WILDCARD, WILDCARD_NOT, EQ, NEQ, IS_EMPTY, NIS_EMPTY, RANGE, IN, NIN, RELATIVE_TIMESTAMP, JSON_WILDCARD, JSON_WILDCARD_NOT, ARRAY_CONTAINS, ARRAY_NOT_CONTAINS)

## The Order object

Schemas:
- `Order` (string, enum: ASC, DESC)
  - (string, enum: ASC, DESC)

## The PolicyListRequest object

Schemas:
- `AndPredicate-Input` (object) AndPredicate.
  - `AND` (array of , required)
    - anyOf:
      - `AndPredicate-Input`
      - `OrPredicate-Input`
      - `Filter`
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
- `Order` (string, enum: ASC, DESC)
  - (string, enum: ASC, DESC)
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
- `Range` (object)
  - `from` (integer, required)
  - `to` (integer, required)
- `SearchType` (string, enum: CONTAINS, NCONTAINS, CONTAINS_IN_LIST, NOT_CONTAINS_IN_LIST, WILDCARD, WILDCARD_NOT, EQ, NEQ, IS_EMPTY, NIS_EMPTY, RANGE, IN, NIN, RELATIVE_TIMESTAMP, JSON_WILDCARD, JSON_WILDCARD_NOT, ARRAY_CONTAINS, ARRAY_NOT_CONTAINS)
  - (string, enum: CONTAINS, NCONTAINS, CONTAINS_IN_LIST, NOT_CONTAINS_IN_LIST, WILDCARD, WILDCARD_NOT, EQ, NEQ, IS_EMPTY, NIS_EMPTY, RANGE, IN, NIN, RELATIVE_TIMESTAMP, JSON_WILDCARD, JSON_WILDCARD_NOT, ARRAY_CONTAINS, ARRAY_NOT_CONTAINS)
- `Sort` (object)
  - `FIELD` (string, required)
  - `ORDER` (`Order`, required)

## The PolicyMode object

Schemas:
- `PolicyMode` (string, enum: DEFAULT, CUSTOM)
  - (string, enum: DEFAULT, CUSTOM)

## The PolicyModifyRequest object

Schemas:
- `AndPredicate-Input` (object) AndPredicate.
  - `AND` (array of , required)
    - anyOf:
      - `AndPredicate-Input`
      - `OrPredicate-Input`
      - `Filter`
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
- `Range` (object)
  - `from` (integer, required)
  - `to` (integer, required)
- `SearchType` (string, enum: CONTAINS, NCONTAINS, CONTAINS_IN_LIST, NOT_CONTAINS_IN_LIST, WILDCARD, WILDCARD_NOT, EQ, NEQ, IS_EMPTY, NIS_EMPTY, RANGE, IN, NIN, RELATIVE_TIMESTAMP, JSON_WILDCARD, JSON_WILDCARD_NOT, ARRAY_CONTAINS, ARRAY_NOT_CONTAINS)
  - (string, enum: CONTAINS, NCONTAINS, CONTAINS_IN_LIST, NOT_CONTAINS_IN_LIST, WILDCARD, WILDCARD_NOT, EQ, NEQ, IS_EMPTY, NIS_EMPTY, RANGE, IN, NIN, RELATIVE_TIMESTAMP, JSON_WILDCARD, JSON_WILDCARD_NOT, ARRAY_CONTAINS, ARRAY_NOT_CONTAINS)

## The PolicyResponse object

Schemas:
- `AndPredicate-Output` (object) AndPredicate.
  - `AND` (array of , required)
    - anyOf:
      - `AndPredicate-Output`
      - `OrPredicate-Output`
      - `Filter`
- `AssetMatchingType-Output` (string, enum: ASSET_GROUPS, ALL_ASSETS, CLOUD_ACCOUNTS) AssetMatchingType.
  - (string, enum: ASSET_GROUPS, ALL_ASSETS, CLOUD_ACCOUNTS)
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

## The PublicPolicyCreateRequest object

Schemas:
- `AndPredicate-Input` (object) AndPredicate.
  - `AND` (array of , required)
    - anyOf:
      - `AndPredicate-Input`
      - `OrPredicate-Input`
      - `Filter`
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
- `PublicAssetMatchingType` (string, enum: ALL_ASSETS, ASSET_GROUPS, CLOUD_ACCOUNTS) AssetMatchingType.
  - (string, enum: ALL_ASSETS, ASSET_GROUPS, CLOUD_ACCOUNTS)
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
- `PublicRuleMatchingType` (string, enum: ALL_RULES, RULES, RULE_FILTER) RuleMatchingType.
  - (string, enum: ALL_RULES, RULES, RULE_FILTER)
- `Range` (object)
  - `from` (integer, required)
  - `to` (integer, required)
- `SearchType` (string, enum: CONTAINS, NCONTAINS, CONTAINS_IN_LIST, NOT_CONTAINS_IN_LIST, WILDCARD, WILDCARD_NOT, EQ, NEQ, IS_EMPTY, NIS_EMPTY, RANGE, IN, NIN, RELATIVE_TIMESTAMP, JSON_WILDCARD, JSON_WILDCARD_NOT, ARRAY_CONTAINS, ARRAY_NOT_CONTAINS)
  - (string, enum: CONTAINS, NCONTAINS, CONTAINS_IN_LIST, NOT_CONTAINS_IN_LIST, WILDCARD, WILDCARD_NOT, EQ, NEQ, IS_EMPTY, NIS_EMPTY, RANGE, IN, NIN, RELATIVE_TIMESTAMP, JSON_WILDCARD, JSON_WILDCARD_NOT, ARRAY_CONTAINS, ARRAY_NOT_CONTAINS)

## The PublicPolicyModifyRequest object

Schemas:
- `AndPredicate-Input` (object) AndPredicate.
  - `AND` (array of , required)
    - anyOf:
      - `AndPredicate-Input`
      - `OrPredicate-Input`
      - `Filter`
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
- `PublicAssetMatchingType` (string, enum: ALL_ASSETS, ASSET_GROUPS, CLOUD_ACCOUNTS) AssetMatchingType.
  - (string, enum: ALL_ASSETS, ASSET_GROUPS, CLOUD_ACCOUNTS)
- `PublicPolicyModifyRequest` (object)
  - `asset_matching_type` (): Type of asset matching for the policy
    - anyOf:
      - `PublicAssetMatchingType`
      - (null)
    - (): Type of asset matching for the policy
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
  - `description` (): Description of the policy
    - anyOf:
      - (string)
      - (null)
    - (): Description of the policy
  - `enabled` (): Whether the policy is enabled or not
    - anyOf:
      - (boolean)
      - (null)
    - (): Whether the policy is enabled or not
  - `labels` (): Labels associated with the policy
    - anyOf:
      - (array of string)
      - (null)
    - (): Labels associated with the policy
  - `name` (): Name of the policy
    - anyOf:
      - (string)
      - (null)
    - (): Name of the policy
  - `rule_matching_type` (): Type of rule matching for the policy
    - anyOf:
      - `PublicRuleMatchingType`
      - (null)
    - (): Type of rule matching for the policy
- `PublicRuleMatchingType` (string, enum: ALL_RULES, RULES, RULE_FILTER) RuleMatchingType.
  - (string, enum: ALL_RULES, RULES, RULE_FILTER)
- `Range` (object)
  - `from` (integer, required)
  - `to` (integer, required)
- `SearchType` (string, enum: CONTAINS, NCONTAINS, CONTAINS_IN_LIST, NOT_CONTAINS_IN_LIST, WILDCARD, WILDCARD_NOT, EQ, NEQ, IS_EMPTY, NIS_EMPTY, RANGE, IN, NIN, RELATIVE_TIMESTAMP, JSON_WILDCARD, JSON_WILDCARD_NOT, ARRAY_CONTAINS, ARRAY_NOT_CONTAINS)
  - (string, enum: CONTAINS, NCONTAINS, CONTAINS_IN_LIST, NOT_CONTAINS_IN_LIST, WILDCARD, WILDCARD_NOT, EQ, NEQ, IS_EMPTY, NIS_EMPTY, RANGE, IN, NIN, RELATIVE_TIMESTAMP, JSON_WILDCARD, JSON_WILDCARD_NOT, ARRAY_CONTAINS, ARRAY_NOT_CONTAINS)

## The Range object

Schemas:
- `Range` (object)
  - `from` (integer, required)
  - `to` (integer, required)

## The RuleMatchingType-Output object

Schemas:
- `RuleMatchingType-Output` (string, enum: RULE_FILTER, RULES, ALL_RULES) RuleMatchingType.
  - (string, enum: RULE_FILTER, RULES, ALL_RULES)

## The SearchType object

Schemas:
- `SearchType` (string, enum: CONTAINS, NCONTAINS, CONTAINS_IN_LIST, NOT_CONTAINS_IN_LIST, WILDCARD, WILDCARD_NOT, EQ, NEQ, IS_EMPTY, NIS_EMPTY, RANGE, IN, NIN, RELATIVE_TIMESTAMP, JSON_WILDCARD, JSON_WILDCARD_NOT, ARRAY_CONTAINS, ARRAY_NOT_CONTAINS)
  - (string, enum: CONTAINS, NCONTAINS, CONTAINS_IN_LIST, NOT_CONTAINS_IN_LIST, WILDCARD, WILDCARD_NOT, EQ, NEQ, IS_EMPTY, NIS_EMPTY, RANGE, IN, NIN, RELATIVE_TIMESTAMP, JSON_WILDCARD, JSON_WILDCARD_NOT, ARRAY_CONTAINS, ARRAY_NOT_CONTAINS)

## The Sort object

Schemas:
- `Order` (string, enum: ASC, DESC)
  - (string, enum: ASC, DESC)
- `Sort` (object)
  - `FIELD` (string, required)
  - `ORDER` (`Order`, required)

## The PolicyErrorResponse object

Schemas:
- `ErrorExtra` (object)
  - `field` (string, required)
  - `message` (string, required)
- `ErrorMetadata` (object)
  - `err_extra` ()
    - anyOf:
      - (array of `ErrorExtra`)
      - (null)
- `PolicyErrorResponse` (object) ErrorResponse.
  - `err_msg` (string, required)
  - `metadata` ()
    - anyOf:
      - `ErrorMetadata`
      - (null)

## The PolicyListResponse object

Schemas:
- `AndPredicate-Output` (object) AndPredicate.
  - `AND` (array of , required)
    - anyOf:
      - `AndPredicate-Output`
      - `OrPredicate-Output`
      - `Filter`
- `AssetMatchingType-Output` (string, enum: ASSET_GROUPS, ALL_ASSETS, CLOUD_ACCOUNTS) AssetMatchingType.
  - (string, enum: ASSET_GROUPS, ALL_ASSETS, CLOUD_ACCOUNTS)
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
- `OrPredicate-Output` (object) OrPredicate.
  - `OR` (array of , required)
    - anyOf:
      - `AndPredicate-Output`
      - `OrPredicate-Output`
      - `Filter`
- `PolicyListResponse` (object) ViewDataResponse.
  - `data` (array of `PolicyResponse`, default `[]`)
  - `metadata` ()
    - anyOf:
      - `Metadata`
      - (null)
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

## The PublicAssetMatchingType object

Schemas:
- `PublicAssetMatchingType` (string, enum: ALL_ASSETS, ASSET_GROUPS, CLOUD_ACCOUNTS) AssetMatchingType.
  - (string, enum: ALL_ASSETS, ASSET_GROUPS, CLOUD_ACCOUNTS)

## The PublicRuleMatchingType object

Schemas:
- `PublicRuleMatchingType` (string, enum: ALL_RULES, RULES, RULE_FILTER) RuleMatchingType.
  - (string, enum: ALL_RULES, RULES, RULE_FILTER)

## The InternalAssetMatchingType object

Schemas:
- `InternalAssetMatchingType` (string, enum: ASSET_GROUPS, ALL_ASSETS, CLOUD_ACCOUNTS) AssetMatchingType.
  - (string, enum: ASSET_GROUPS, ALL_ASSETS, CLOUD_ACCOUNTS)

## The InternalRuleMatchingType object

Schemas:
- `InternalRuleMatchingType` (string, enum: RULE_FILTER, RULES, ALL_RULES) RuleMatchingType.
  - (string, enum: RULE_FILTER, RULES, ALL_RULES)
