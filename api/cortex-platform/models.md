# Models
Applies to: XSIAM XDR CLOUD
src: xsiam-api/cortex-platform/models, xdr-api/cortex-platform/models, cortex-cloud-api/cortex-platform/models

[only XSIAM XDR]

## The EditPreventionPolicyRequest object

Schemas:
- `EditPreventionPolicyRequest` (object)
  - `request_data` (`EditPreventionPolicyRequestData`, required)
- `EditPreventionPolicyRequestData` (object)
  - `edit_requests` (array of `PreventionPolicyEditParameters`, required, minItems 1): List of policy rule edits to apply. All edits are validated before any change is persisted.
- `PolicyAndFilter` (object)
  - `AND` (array of `SearchCondition`, required, minItems 1): List of search condition objects (all must match).
- `PolicyOrFilter` (object)
  - `OR` (array of `PolicyAndFilter`, required, minItems 2): List of AND-groups (at least two). The rule matches if any group matches.
- `PreventionPolicyEditParameters` (object)
  - `agent_settings_id` (integer): ID of the **Agent Settings** profile to assign to this rule. The profile must exist, be of type `AGENT_SETTINGS`, and match the rule's OS platform.
  - `description` (string): New description for the rule. Must be a string (may be empty only if the field is omitted entirely; an explicit empty string is rejected). Cannot be set on the default rule.
  - `exceptions_id` (integer): ID of the **Exceptions** profile to assign to this rule. The profile must exist, be of type `EXCEPTIONS`, and match the rule's OS platform.
  - `exploit_id` (integer): ID of the **Exploit** profile to assign to this rule. The profile must exist, be of type `EXPLOIT`, and match the rule's OS platform.
  - `id` (string, required, minLength 32, maxLength 32, pattern `^[0-9a-fA-F]{32}$`): 32-character hexadecimal UUID of the prevention policy rule to edit. Must be an existing rule ID.
  - `malware_id` (integer): ID of the **Malware** profile to assign to this rule. The profile must exist, be of type `MALWARE`, and match the rule's OS platform.
  - `name` (string, minLength 1): New display name for the rule. Must be a non-empty string. Cannot be set on the default (catch-all) rule.
  - `restrictions_id` (integer): ID of the **Restrictions** profile to assign to this rule. The profile must exist, be of type `RESTRICTIONS`, and match the rule's OS platform.
  - `target_filter` (object): Replaces the rule's target filter. Must be a valid filter object (see `TargetFilter`). Cannot be set on the default rule. The locked portion of the existing filter is preserved automatically.
    - allOf:
      - `TargetFilter`
    - (object): Replaces the rule's target filter. Must be a valid filter object (see `TargetFilter`). Cannot be set on the default rule. The locked portion of the existing filter is preserved automatically.
- `SearchCondition` (object)
  - `field` (string, required): The endpoint attribute to filter on. Must be one of: `agent_type`, `group_id`, `hostname`, `os_description`, `tags`.
  - `operator` (string, required): Comparison operator. Valid operators depend on the field: - `agent_type`: `EQ`, `NEQ` - `group_id`: `AGENTS_GROUP_EQ`, `AGENTS_GROUP_NEQ` - `hostname`, `os_description`: string operators (e.g. `EQ`, `NEQ`, `CONTAINS`) - `tags`: string or list operators
  - `value` (required): The value to compare against. Type depends on the field: - `agent_type`: string (AgentType enum value) - `group_id`: string (group name) - `hostname`, `os_description`: string - `tags`: string or array of strings
    - oneOf:
      - (string)
      - (array of string)
    - (): The value to compare against. Type depends on the field: - `agent_type`: string (AgentType enum value) - `group_id`: string (group name) - `hostname`, `os_description`: string - `tags`: string or array of strings
- `TargetFilter` (object): Defines which endpoints the policy rule targets. The filter is a structured condition tree with a single root connector (`AND` or `OR`). See the [Target Filter Fields](https://app.gitbook.com/s/1ZrobAtcwfCDWAJAWeuj/cortex-platform/cortex-platform-papi-tables#target-filter-fields) table for allowed filter fields.
  - Defines which endpoints the policy rule targets. The filter is a structured condition tree with a single root connector (`AND` or `OR`). See the [Target Filter Fields](https://app.gitbook.com/s/1ZrobAtcwfCDWAJAWeuj/cortex-platform/cortex-platform-papi-tables#target-filter-fields) table for allowed filter fields.
  - `filterData` (object): Root of the condition tree. Must contain exactly one key: either `AND` or `OR`.
    - oneOf:
      - `PolicyAndFilter`
      - `PolicyOrFilter`
    - (object): Root of the condition tree. Must contain exactly one key: either `AND` or `OR`.

## The EditPreventionPolicyRequestData object

Schemas:
- `EditPreventionPolicyRequestData` (object)
  - `edit_requests` (array of `PreventionPolicyEditParameters`, required, minItems 1): List of policy rule edits to apply. All edits are validated before any change is persisted.
- `PolicyAndFilter` (object)
  - `AND` (array of `SearchCondition`, required, minItems 1): List of search condition objects (all must match).
- `PolicyOrFilter` (object)
  - `OR` (array of `PolicyAndFilter`, required, minItems 2): List of AND-groups (at least two). The rule matches if any group matches.
- `PreventionPolicyEditParameters` (object)
  - `agent_settings_id` (integer): ID of the **Agent Settings** profile to assign to this rule. The profile must exist, be of type `AGENT_SETTINGS`, and match the rule's OS platform.
  - `description` (string): New description for the rule. Must be a string (may be empty only if the field is omitted entirely; an explicit empty string is rejected). Cannot be set on the default rule.
  - `exceptions_id` (integer): ID of the **Exceptions** profile to assign to this rule. The profile must exist, be of type `EXCEPTIONS`, and match the rule's OS platform.
  - `exploit_id` (integer): ID of the **Exploit** profile to assign to this rule. The profile must exist, be of type `EXPLOIT`, and match the rule's OS platform.
  - `id` (string, required, minLength 32, maxLength 32, pattern `^[0-9a-fA-F]{32}$`): 32-character hexadecimal UUID of the prevention policy rule to edit. Must be an existing rule ID.
  - `malware_id` (integer): ID of the **Malware** profile to assign to this rule. The profile must exist, be of type `MALWARE`, and match the rule's OS platform.
  - `name` (string, minLength 1): New display name for the rule. Must be a non-empty string. Cannot be set on the default (catch-all) rule.
  - `restrictions_id` (integer): ID of the **Restrictions** profile to assign to this rule. The profile must exist, be of type `RESTRICTIONS`, and match the rule's OS platform.
  - `target_filter` (object): Replaces the rule's target filter. Must be a valid filter object (see `TargetFilter`). Cannot be set on the default rule. The locked portion of the existing filter is preserved automatically.
    - allOf:
      - `TargetFilter`
    - (object): Replaces the rule's target filter. Must be a valid filter object (see `TargetFilter`). Cannot be set on the default rule. The locked portion of the existing filter is preserved automatically.
- `SearchCondition` (object)
  - `field` (string, required): The endpoint attribute to filter on. Must be one of: `agent_type`, `group_id`, `hostname`, `os_description`, `tags`.
  - `operator` (string, required): Comparison operator. Valid operators depend on the field: - `agent_type`: `EQ`, `NEQ` - `group_id`: `AGENTS_GROUP_EQ`, `AGENTS_GROUP_NEQ` - `hostname`, `os_description`: string operators (e.g. `EQ`, `NEQ`, `CONTAINS`) - `tags`: string or list operators
  - `value` (required): The value to compare against. Type depends on the field: - `agent_type`: string (AgentType enum value) - `group_id`: string (group name) - `hostname`, `os_description`: string - `tags`: string or array of strings
    - oneOf:
      - (string)
      - (array of string)
    - (): The value to compare against. Type depends on the field: - `agent_type`: string (AgentType enum value) - `group_id`: string (group name) - `hostname`, `os_description`: string - `tags`: string or array of strings
- `TargetFilter` (object): Defines which endpoints the policy rule targets. The filter is a structured condition tree with a single root connector (`AND` or `OR`). See the [Target Filter Fields](https://app.gitbook.com/s/1ZrobAtcwfCDWAJAWeuj/cortex-platform/cortex-platform-papi-tables#target-filter-fields) table for allowed filter fields.
  - Defines which endpoints the policy rule targets. The filter is a structured condition tree with a single root connector (`AND` or `OR`). See the [Target Filter Fields](https://app.gitbook.com/s/1ZrobAtcwfCDWAJAWeuj/cortex-platform/cortex-platform-papi-tables#target-filter-fields) table for allowed filter fields.
  - `filterData` (object): Root of the condition tree. Must contain exactly one key: either `AND` or `OR`.
    - oneOf:
      - `PolicyAndFilter`
      - `PolicyOrFilter`
    - (object): Root of the condition tree. Must contain exactly one key: either `AND` or `OR`.

## The PreventionPolicyEditParameters object

Schemas:
- `PolicyAndFilter` (object)
  - `AND` (array of `SearchCondition`, required, minItems 1): List of search condition objects (all must match).
- `PolicyOrFilter` (object)
  - `OR` (array of `PolicyAndFilter`, required, minItems 2): List of AND-groups (at least two). The rule matches if any group matches.
- `PreventionPolicyEditParameters` (object)
  - `agent_settings_id` (integer): ID of the **Agent Settings** profile to assign to this rule. The profile must exist, be of type `AGENT_SETTINGS`, and match the rule's OS platform.
  - `description` (string): New description for the rule. Must be a string (may be empty only if the field is omitted entirely; an explicit empty string is rejected). Cannot be set on the default rule.
  - `exceptions_id` (integer): ID of the **Exceptions** profile to assign to this rule. The profile must exist, be of type `EXCEPTIONS`, and match the rule's OS platform.
  - `exploit_id` (integer): ID of the **Exploit** profile to assign to this rule. The profile must exist, be of type `EXPLOIT`, and match the rule's OS platform.
  - `id` (string, required, minLength 32, maxLength 32, pattern `^[0-9a-fA-F]{32}$`): 32-character hexadecimal UUID of the prevention policy rule to edit. Must be an existing rule ID.
  - `malware_id` (integer): ID of the **Malware** profile to assign to this rule. The profile must exist, be of type `MALWARE`, and match the rule's OS platform.
  - `name` (string, minLength 1): New display name for the rule. Must be a non-empty string. Cannot be set on the default (catch-all) rule.
  - `restrictions_id` (integer): ID of the **Restrictions** profile to assign to this rule. The profile must exist, be of type `RESTRICTIONS`, and match the rule's OS platform.
  - `target_filter` (object): Replaces the rule's target filter. Must be a valid filter object (see `TargetFilter`). Cannot be set on the default rule. The locked portion of the existing filter is preserved automatically.
    - allOf:
      - `TargetFilter`
    - (object): Replaces the rule's target filter. Must be a valid filter object (see `TargetFilter`). Cannot be set on the default rule. The locked portion of the existing filter is preserved automatically.
- `SearchCondition` (object)
  - `field` (string, required): The endpoint attribute to filter on. Must be one of: `agent_type`, `group_id`, `hostname`, `os_description`, `tags`.
  - `operator` (string, required): Comparison operator. Valid operators depend on the field: - `agent_type`: `EQ`, `NEQ` - `group_id`: `AGENTS_GROUP_EQ`, `AGENTS_GROUP_NEQ` - `hostname`, `os_description`: string operators (e.g. `EQ`, `NEQ`, `CONTAINS`) - `tags`: string or list operators
  - `value` (required): The value to compare against. Type depends on the field: - `agent_type`: string (AgentType enum value) - `group_id`: string (group name) - `hostname`, `os_description`: string - `tags`: string or array of strings
    - oneOf:
      - (string)
      - (array of string)
    - (): The value to compare against. Type depends on the field: - `agent_type`: string (AgentType enum value) - `group_id`: string (group name) - `hostname`, `os_description`: string - `tags`: string or array of strings
- `TargetFilter` (object): Defines which endpoints the policy rule targets. The filter is a structured condition tree with a single root connector (`AND` or `OR`). See the [Target Filter Fields](https://app.gitbook.com/s/1ZrobAtcwfCDWAJAWeuj/cortex-platform/cortex-platform-papi-tables#target-filter-fields) table for allowed filter fields.
  - Defines which endpoints the policy rule targets. The filter is a structured condition tree with a single root connector (`AND` or `OR`). See the [Target Filter Fields](https://app.gitbook.com/s/1ZrobAtcwfCDWAJAWeuj/cortex-platform/cortex-platform-papi-tables#target-filter-fields) table for allowed filter fields.
  - `filterData` (object): Root of the condition tree. Must contain exactly one key: either `AND` or `OR`.
    - oneOf:
      - `PolicyAndFilter`
      - `PolicyOrFilter`
    - (object): Root of the condition tree. Must contain exactly one key: either `AND` or `OR`.

## The TargetFilter object

Schemas:
- `PolicyAndFilter` (object)
  - `AND` (array of `SearchCondition`, required, minItems 1): List of search condition objects (all must match).
- `PolicyOrFilter` (object)
  - `OR` (array of `PolicyAndFilter`, required, minItems 2): List of AND-groups (at least two). The rule matches if any group matches.
- `SearchCondition` (object)
  - `field` (string, required): The endpoint attribute to filter on. Must be one of: `agent_type`, `group_id`, `hostname`, `os_description`, `tags`.
  - `operator` (string, required): Comparison operator. Valid operators depend on the field: - `agent_type`: `EQ`, `NEQ` - `group_id`: `AGENTS_GROUP_EQ`, `AGENTS_GROUP_NEQ` - `hostname`, `os_description`: string operators (e.g. `EQ`, `NEQ`, `CONTAINS`) - `tags`: string or list operators
  - `value` (required): The value to compare against. Type depends on the field: - `agent_type`: string (AgentType enum value) - `group_id`: string (group name) - `hostname`, `os_description`: string - `tags`: string or array of strings
    - oneOf:
      - (string)
      - (array of string)
    - (): The value to compare against. Type depends on the field: - `agent_type`: string (AgentType enum value) - `group_id`: string (group name) - `hostname`, `os_description`: string - `tags`: string or array of strings
- `TargetFilter` (object): Defines which endpoints the policy rule targets. The filter is a structured condition tree with a single root connector (`AND` or `OR`). See the [Target Filter Fields](https://app.gitbook.com/s/1ZrobAtcwfCDWAJAWeuj/cortex-platform/cortex-platform-papi-tables#target-filter-fields) table for allowed filter fields.
  - Defines which endpoints the policy rule targets. The filter is a structured condition tree with a single root connector (`AND` or `OR`). See the [Target Filter Fields](https://app.gitbook.com/s/1ZrobAtcwfCDWAJAWeuj/cortex-platform/cortex-platform-papi-tables#target-filter-fields) table for allowed filter fields.
  - `filterData` (object): Root of the condition tree. Must contain exactly one key: either `AND` or `OR`.
    - oneOf:
      - `PolicyAndFilter`
      - `PolicyOrFilter`
    - (object): Root of the condition tree. Must contain exactly one key: either `AND` or `OR`.

## The PolicyAndFilter object

Schemas:
- `PolicyAndFilter` (object)
  - `AND` (array of `SearchCondition`, required, minItems 1): List of search condition objects (all must match).
- `SearchCondition` (object)
  - `field` (string, required): The endpoint attribute to filter on. Must be one of: `agent_type`, `group_id`, `hostname`, `os_description`, `tags`.
  - `operator` (string, required): Comparison operator. Valid operators depend on the field: - `agent_type`: `EQ`, `NEQ` - `group_id`: `AGENTS_GROUP_EQ`, `AGENTS_GROUP_NEQ` - `hostname`, `os_description`: string operators (e.g. `EQ`, `NEQ`, `CONTAINS`) - `tags`: string or list operators
  - `value` (required): The value to compare against. Type depends on the field: - `agent_type`: string (AgentType enum value) - `group_id`: string (group name) - `hostname`, `os_description`: string - `tags`: string or array of strings
    - oneOf:
      - (string)
      - (array of string)
    - (): The value to compare against. Type depends on the field: - `agent_type`: string (AgentType enum value) - `group_id`: string (group name) - `hostname`, `os_description`: string - `tags`: string or array of strings

## The PolicyOrFilter object

Schemas:
- `PolicyAndFilter` (object)
  - `AND` (array of `SearchCondition`, required, minItems 1): List of search condition objects (all must match).
- `PolicyOrFilter` (object)
  - `OR` (array of `PolicyAndFilter`, required, minItems 2): List of AND-groups (at least two). The rule matches if any group matches.
- `SearchCondition` (object)
  - `field` (string, required): The endpoint attribute to filter on. Must be one of: `agent_type`, `group_id`, `hostname`, `os_description`, `tags`.
  - `operator` (string, required): Comparison operator. Valid operators depend on the field: - `agent_type`: `EQ`, `NEQ` - `group_id`: `AGENTS_GROUP_EQ`, `AGENTS_GROUP_NEQ` - `hostname`, `os_description`: string operators (e.g. `EQ`, `NEQ`, `CONTAINS`) - `tags`: string or list operators
  - `value` (required): The value to compare against. Type depends on the field: - `agent_type`: string (AgentType enum value) - `group_id`: string (group name) - `hostname`, `os_description`: string - `tags`: string or array of strings
    - oneOf:
      - (string)
      - (array of string)
    - (): The value to compare against. Type depends on the field: - `agent_type`: string (AgentType enum value) - `group_id`: string (group name) - `hostname`, `os_description`: string - `tags`: string or array of strings

## The SearchCondition object

Schemas:
- `SearchCondition` (object)
  - `field` (string, required): The endpoint attribute to filter on. Must be one of: `agent_type`, `group_id`, `hostname`, `os_description`, `tags`.
  - `operator` (string, required): Comparison operator. Valid operators depend on the field: - `agent_type`: `EQ`, `NEQ` - `group_id`: `AGENTS_GROUP_EQ`, `AGENTS_GROUP_NEQ` - `hostname`, `os_description`: string operators (e.g. `EQ`, `NEQ`, `CONTAINS`) - `tags`: string or list operators
  - `value` (required): The value to compare against. Type depends on the field: - `agent_type`: string (AgentType enum value) - `group_id`: string (group name) - `hostname`, `os_description`: string - `tags`: string or array of strings
    - oneOf:
      - (string)
      - (array of string)
    - (): The value to compare against. Type depends on the field: - `agent_type`: string (AgentType enum value) - `group_id`: string (group name) - `hostname`, `os_description`: string - `tags`: string or array of strings

## The SuccessResponse object

Schemas:
- `SuccessResponse` (object)
  - `reply` (boolean): Always `true` on success.

## The ErrorResponse object

Schemas:
- `ErrorResponse` (object)
  - `reply` (object)
    - `err_code` (integer): HTTP-aligned error code.
    - `err_extra` (): Additional context about the error (field names, IDs, invalid values, etc.). Shape varies by error type. Depending on the endpoint, this is a string or an object.
      - oneOf:
        - (string)
        - (object)
      - (): Additional context about the error (field names, IDs, invalid values, etc.). Shape varies by error type. Depending on the endpoint, this is a string or an object.
    - `err_msg` (string): Human-readable error message.

[/only]

## The reply object

[shared B0008]

## The violation object

Schemas:
- `violation` (object)
  - `endpoint_id` (string)
  - `hostname` (string)
  - `ip` (string)
  - `product` (string)
  - `product_id` (string)
  - `serial` (string)
  - `timestamp` (integer)
  - `type` (string)
  - `username` (string)
  - `vendor` (string)
  - `vendor_id` (string)
  - `violation_id` (integer)

## The GetAttackSurfaceRulesRequest object

Schemas:
- `AttackSurfaceRulesFilter` (object)
  - `field` (string, enum: attack_surface_rule_id, category, priority, enabled_status, asm_alert_categories): Identifies the alert field the filter is matching. Filters are based on the following keywords: - enabled_status - category - priority - attack_surface_rule_id - asm_alert_categories
  - `operator` (string, enum: in): String that identifies the comparison operator you want to use for this filter. - in
  - `value` (): Value that this filter must match. The contents of this field will differ depending on the alert field that you specified for this filter
    - oneOf:
      - (string)
      - (array of string)
    - (): Value that this filter must match. The contents of this field will differ depending on the alert field that you specified for this filter
- `GetAttackSurfaceRulesRequest` (object)
  - `request_data` (`GetAttackSurfaceRulesRequestData`, required)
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

## The GetAttackSurfaceRulesRequestData object

Schemas:
- `AttackSurfaceRulesFilter` (object)
  - `field` (string, enum: attack_surface_rule_id, category, priority, enabled_status, asm_alert_categories): Identifies the alert field the filter is matching. Filters are based on the following keywords: - enabled_status - category - priority - attack_surface_rule_id - asm_alert_categories
  - `operator` (string, enum: in): String that identifies the comparison operator you want to use for this filter. - in
  - `value` (): Value that this filter must match. The contents of this field will differ depending on the alert field that you specified for this filter
    - oneOf:
      - (string)
      - (array of string)
    - (): Value that this filter must match. The contents of this field will differ depending on the alert field that you specified for this filter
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

## The AttackSurfaceRulesFilter object

Schemas:
- `AttackSurfaceRulesFilter` (object)
  - `field` (string, enum: attack_surface_rule_id, category, priority, enabled_status, asm_alert_categories): Identifies the alert field the filter is matching. Filters are based on the following keywords: - enabled_status - category - priority - attack_surface_rule_id - asm_alert_categories
  - `operator` (string, enum: in): String that identifies the comparison operator you want to use for this filter. - in
  - `value` (): Value that this filter must match. The contents of this field will differ depending on the alert field that you specified for this filter
    - oneOf:
      - (string)
      - (array of string)
    - (): Value that this filter must match. The contents of this field will differ depending on the alert field that you specified for this filter

## The GetAttackSurfaceRulesSort object

Schemas:
- `GetAttackSurfaceRulesSort` (object): Identifies the sort order for the result set. By default, the sort is defined as created, DESC.
  - Identifies the sort order for the result set. By default, the sort is defined as created, DESC.
  - `field` (string, default `created`, enum: enabled_status, priority, category, attack_surface_rule_id, attack_surface_rule_name, created)
  - `keyword` (string, default `desc`, enum: ASC, asc, DESC, desc): Can either be ASC (ascending order) or DESC (descending order).

## The GetAttackSurfaceRulesResponse object

Schemas:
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
- `AttackSurfaceRulesPage` (object)
  - `attack_surface_rules` (array of `AttackSurfaceRule`, required)
  - `result_count` (integer, required, minimum 0)
  - `total_count` (integer, required, minimum 0)
- `GetAttackSurfaceRulesResponse` (object)
  - `reply` (`AttackSurfaceRulesPage`, required)

## The AttackSurfaceRulesPage object

Schemas:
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
- `AttackSurfaceRulesPage` (object)
  - `attack_surface_rules` (array of `AttackSurfaceRule`, required)
  - `result_count` (integer, required, minimum 0)
  - `total_count` (integer, required, minimum 0)

## The AttackSurfaceRule object

Schemas:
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

## The DefaultApiErrorResponse object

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

## The GenericReply object

Schemas:
- `GenericReply` (object)
  - `err_code` (string): HTTP response code.
  - `err_extra` (string): Additional information describing the error.
  - `err_msg` (string): Error message.

## The Error object

[only XSIAM CLOUD]

Schemas:
- `Error` (object)
  - `code` (integer): Error code
  - `errors` (object): Errors
  - `message` (string): Error message
  - `status` (string): Error name

[/only]

[only XDR]

Schemas:
- `Error` (object)
  - `code` (integer): Error code
  - `errors` (object): Errors
  - `message` (string): Additional context or details about the error
  - `status` (string): Error name

[/only]

## The VersionObj object

Schemas:
- `VersionObj` (object)
  - `version` (string, required): Cortex CLI version

## The NormalizedFields object

Schemas:
- `NormalizedFields` (object)
  - `xdm.application_protocol` (string)
  - `xdm.cloud.function.id` (string)
  - `xdm.cloud.function.name` (string)
  - `xdm.cloud.function.request_id` (string)
  - `xdm.cloud.function.runtime` (string)
  - `xdm.cloud.function.version` (string)
  - `xdm.cloud.project` (string)
  - `xdm.cloud.project_id` (string)
  - `xdm.cloud.provider` (string)
  - `xdm.cloud.region` (string)
  - `xdm.domain` (string)
  - `xdm.email.attachment.filename` (string)
  - `xdm.email.attachment.sha256` (string)
  - `xdm.email.sender` (string)
  - `xdm.event.type` (string)
  - `xdm.file.filename` (string)
  - `xdm.file.group_id` (string)
  - `xdm.file.group_name` (string)
  - `xdm.file.last_modified` (integer)
  - `xdm.file.metadata_change_time` (integer)
  - `xdm.file.owner_id` (string)
  - `xdm.file.owner_name` (string)
  - `xdm.file.path` (string)
  - `xdm.file.permissions.group` (array of string)
  - `xdm.file.permissions.others` (array of string)
  - `xdm.file.permissions.owner` (array of string)
  - `xdm.file.position.end.character` (integer)
  - `xdm.file.position.end.line` (integer)
  - `xdm.file.position.start.character` (integer)
  - `xdm.file.position.start.line` (integer)
  - `xdm.file.sha256` (string)
  - `xdm.file.size` (integer)
  - `xdm.malware.layer_id` (string)
  - `xdm.malware.verdict` (string)
  - `xdm.malware.virus_total_link` (string)
  - `xdm.observer.name` (string)
  - `xdm.observer.sub_type` (string)
  - `xdm.observer.type` (string)
  - `xdm.observer.unique_identifier` (string)
  - `xdm.secret.layer_id` (string)
  - `xdm.secret.secret_type` (string)
  - `xdm.secret.snippet` (string)
  - `xdm.secret.unique_identifier` (string)
  - `xdm.software_package.dependency_type` (string)
  - `xdm.software_package.installation_type` (string)
  - `xdm.software_package.language` (string)
  - `xdm.software_package.layer_id` (string)
  - `xdm.software_package.package_manager` (string)
  - `xdm.software_package.purl` (string)
  - `xdm.software_package.type` (string)
  - `xdm.software_package.version` (string)
  - `xdm.source.agent.identifier` (string)
  - `xdm.source.agent.installation_id` (string)
  - `xdm.source.host.fqdn` (string)
  - `xdm.source.host.hostname` (string)
  - `xdm.source.host.ipv4_addresses` (array of string)
  - `xdm.source.host.os_family` (string)
  - `xdm.source.identity.username` (string)
  - `xdm.source.ipv4` (string)
  - `xdm.source.location.country` (string)
  - `xdm.source.process.causality_id` (string)
  - `xdm.source.process.command_line` (string)
  - `xdm.source.process.executable.filename` (string)
  - `xdm.source.process.executable.path` (string)
  - `xdm.source.process.executable.sha256` (string)
  - `xdm.source.process.executable.signature_status` (string)
  - `xdm.source.process.name` (string)
  - `xdm.target.agent.identifier` (string)
  - `xdm.target.file.filename` (string)
  - `xdm.target.file.sha256` (string)
  - `xdm.target.host.hostname` (string)
  - `xdm.target.host.ipv4_addresses` (array of string)
  - `xdm.target.host.ipv6_addresses` (array of string)
  - `xdm.target.identity.username` (string)
  - `xdm.target.ipv4` (array of string)
  - `xdm.target.ipv6` (array of string)
  - `xdm.target.location.country` (string)
  - `xdm.target.module.filename` (string)
  - `xdm.target.module.sha256` (string)
  - `xdm.target.port` (integer)
  - `xdm.target.process.command_line` (string)
  - `xdm.target.process.executable.filename` (string)
  - `xdm.target.process.executable.path` (array of string)
  - `xdm.target.process.executable.sha256` (string)
  - `xdm.target.process.executable.signature_status` (string)
  - `xdm.target.process.executable.signer` (array of string)
  - `xdm.target.process.name` (string)
  - `xdm.target.registry.data` (string)
  - `xdm.target.registry.key` (string)
  - `xdm.target.registry.value` (string)
  - `xdm.target.url` (string)
  - `xdm.url` (string)
  - `xdm.vulnerability.cve_id` (string)
  - `xdm.vulnerability.cve_risk_factors` (array of string)
  - `xdm.vulnerability.cvss_score` (number float)
  - `xdm.vulnerability.cvss_vector` (string)
  - `xdm.vulnerability.fix_versions` (array of string)
  - `xdm.vulnerability.severity` (string, enum: INFO, LOW, MEDIUM, HIGH, CRITICAL)

## The GetDataRequest object

Schemas:
- `FilterRequest` (object): Filter condition to apply to the query
  - Filter condition to apply to the query
  - `field` (string, required, minLength 1): The field name to filter on. Available fields include: - `distribution_id` - `name` - `description` - `package_type` - `platform` - `agent_version` - `status`
  - `operator` (string, required, minLength 1, enum: eq, neq, contains, not_contains): Comparison operator to use for filtering. **Note:** The `package_type`, `platform`, and `status` fields are **enum** types and therefore do not support the `contains` or `not_contains` filter operators.
  - `value` (required): The value to compare against. Type should match the field type. Can be a string or number depending on the operator. **Examples:** * If the `field` is `status`, the `value` can be `completed`, `in_progress`, or `failed` * If the `field` is `platform`, the `value` can be a string such as `windows`, `macos`, `ios`, `serverless`, or `linux` * If the `field` is `package_type`, the `value` can be `standalone`, `kubernetes`, `upgrade`, or `helm`
    - oneOf:
      - (string)
      - (integer)
    - (): The value to compare against. Type should match the field type. Can be a string or number depending on the operator. **Examples:** * If the `field` is `status`, the `value` can be `completed`, `in_progress`, or `failed` * If the `field` is `platform`, the `value` can be a string such as `windows`, `macos`, `ios`, `serverless`, or `linux` * If the `field` is `package_type`, the `value` can be `standalone`, `kubernetes`, `upgrade`, or `helm`
- `GetDataRequest` (object): Request body containing pagination, sorting, and filtering parameters.
  - Request body containing pagination, sorting, and filtering parameters.
  - `filters` (array of `FilterRequest`): Array of filter conditions to apply. Multiple filters are combined with either `AND` or `OR` logic.
  - `search_from` (integer, minimum 0, default `0`): Starting index for pagination (zero-based). Defines the offset from which to begin returning results.
  - `search_to` (integer, minimum 1, maximum 100, default `100`): Ending index for pagination (exclusive). Defines the maximum number of results to return (`search_to` - `search_from`). The maximum allowed value is <=100. Requests exceeding this limit will return a 400 error.
  - `sort` (`SortingRequest`)
- `SortingRequest` (object): Sorting criteria for query results.
  - Sorting criteria for query results.
  - `field` (string, required, minLength 1): The field name to filter on. Available fields include: - `distribution_id` - `name` - `description` - `package_type` - `platform` - `agent_version` - `status`
  - `keyword` (string, required, enum: asc, desc): Determines the sort order.

## The SortingRequest object

Schemas:
- `SortingRequest` (object): Sorting criteria for query results.
  - Sorting criteria for query results.
  - `field` (string, required, minLength 1): The field name to filter on. Available fields include: - `distribution_id` - `name` - `description` - `package_type` - `platform` - `agent_version` - `status`
  - `keyword` (string, required, enum: asc, desc): Determines the sort order.

## The FilterRequest object

Schemas:
- `FilterRequest` (object): Filter condition to apply to the query
  - Filter condition to apply to the query
  - `field` (string, required, minLength 1): The field name to filter on. Available fields include: - `distribution_id` - `name` - `description` - `package_type` - `platform` - `agent_version` - `status`
  - `operator` (string, required, minLength 1, enum: eq, neq, contains, not_contains): Comparison operator to use for filtering. **Note:** The `package_type`, `platform`, and `status` fields are **enum** types and therefore do not support the `contains` or `not_contains` filter operators.
  - `value` (required): The value to compare against. Type should match the field type. Can be a string or number depending on the operator. **Examples:** * If the `field` is `status`, the `value` can be `completed`, `in_progress`, or `failed` * If the `field` is `platform`, the `value` can be a string such as `windows`, `macos`, `ios`, `serverless`, or `linux` * If the `field` is `package_type`, the `value` can be `standalone`, `kubernetes`, `upgrade`, or `helm`
    - oneOf:
      - (string)
      - (integer)
    - (): The value to compare against. Type should match the field type. Can be a string or number depending on the operator. **Examples:** * If the `field` is `status`, the `value` can be `completed`, `in_progress`, or `failed` * If the `field` is `platform`, the `value` can be a string such as `windows`, `macos`, `ios`, `serverless`, or `linux` * If the `field` is `package_type`, the `value` can be `standalone`, `kubernetes`, `upgrade`, or `helm`

## The PublicGetDataResponse object

Schemas:
- `Distribution` (object): Represents an agent distribution package/installer
  - Represents an agent distribution package/installer
  - `agent_type` (string, enum: standard, targeted, cloud_optimized, ): Specifies the type of agent package associated with the distribution. Defaults to `standard` if `agent_type` is omitted or set to `null` during distribution creation.
  - `agent_version` (string): Version number of the agent in semantic versioning format
  - `created_by` (string): Name of the user or API Key ID that created the distribution.
  - `creation_time` (integer): Unix timestamp (milliseconds) when the distribution was created.
  - `description` (string): Detailed description of the distribution, its features, or release notes
  - `distribution_id` (string): Unique identifier for the distribution
  - `eol_time` (integer int64): Unix timestamp in milliseconds (UTC) indicating the date and time when the resource reaches End-of-Life (EOL).
  - `modification_time` (integer): Unix timestamp (milliseconds) when the distribution was modified.
  - `name` (string): Human-readable name of the distribution
  - `package_type` (string, enum: standalone, upgrade, kubernetes, helm, ecs_fargate, serverless, tanzu, ): Type of installation package. Returns `null` for package type with no mapping (for example, `caas_embedded`).
  - `platform` (string): Target operating system or platform
  - `status` (string, enum: completed, in_progress, failed, ): Current lifecycle status of the distribution.
  - `supported_packages` (array of string): List of package formats supported by this distribution
  - `tags` (array of string): Array of tags for categorization and filtering
- `PublicGetDataResponse` (object): Response object containing the list of distributions and metadata
  - Response object containing the list of distributions and metadata
  - `reply` (object, required): Container object for the response data
    - `data` (array of `Distribution`): Array of distribution objects matching the filter criteria
    - `filter_count` (integer): Number of distributions returned in the current response after applying filters.
    - `total_count` (integer): Total number of distributions available in the system without filters.

## The Distribution object

Schemas:
- `Distribution` (object): Represents an agent distribution package/installer
  - Represents an agent distribution package/installer
  - `agent_type` (string, enum: standard, targeted, cloud_optimized, ): Specifies the type of agent package associated with the distribution. Defaults to `standard` if `agent_type` is omitted or set to `null` during distribution creation.
  - `agent_version` (string): Version number of the agent in semantic versioning format
  - `created_by` (string): Name of the user or API Key ID that created the distribution.
  - `creation_time` (integer): Unix timestamp (milliseconds) when the distribution was created.
  - `description` (string): Detailed description of the distribution, its features, or release notes
  - `distribution_id` (string): Unique identifier for the distribution
  - `eol_time` (integer int64): Unix timestamp in milliseconds (UTC) indicating the date and time when the resource reaches End-of-Life (EOL).
  - `modification_time` (integer): Unix timestamp (milliseconds) when the distribution was modified.
  - `name` (string): Human-readable name of the distribution
  - `package_type` (string, enum: standalone, upgrade, kubernetes, helm, ecs_fargate, serverless, tanzu, ): Type of installation package. Returns `null` for package type with no mapping (for example, `caas_embedded`).
  - `platform` (string): Target operating system or platform
  - `status` (string, enum: completed, in_progress, failed, ): Current lifecycle status of the distribution.
  - `supported_packages` (array of string): List of package formats supported by this distribution
  - `tags` (array of string): Array of tags for categorization and filtering

## The DistributionName object

Schemas:
- `DistributionName` (string, minLength 1, maxLength 100): The name of the installation package.
  - (string, minLength 1, maxLength 100): The name of the installation package.

## The EndpointTags object

Schemas:
- `EndpointTags` (array of string, items minLength 1, items maxLength 64): List of endpoint tags to associate with the distribution package. Tags must already exist in the system. Items: Must not be empty, whitespace-only, or contain control characters.
  - (array of string, items minLength 1, items maxLength 64): List of endpoint tags to associate with the distribution package. Tags must already exist in the system. Items: Must not be empty, whitespace-only, or contain control characters.

## The Proxy object

Schemas:
- `Proxy` (string): Proxy address as `host:port`, `ipv4:port` or `[ipv6]:port`.
  - (string): Proxy address as `host:port`, `ipv4:port` or `[ipv6]:port`.

## The CreateInstallerDistributionRequest object

Schemas:
- `AgentType` (string, enum: targeted, cloud_optimized, standard): Optional. When provided, returns only modules supported by that agent type. - `standard`: Returns the full-featured modules supported by the agent. - `targeted`: Returns the modules supported by the Targeted agent type - `cloud_optimized`: Returns the modules supported by the Cloud-optimized agent type (Linux only). Note: When `agent_type` is specified, the response includes only modules supported by the selected agent type. When omitted, the endpoint returns the `standard` module list, preserving the default behavior.
  - (string, enum: targeted, cloud_optimized, standard): Optional. When provided, returns only modules supported by that agent type. - `standard`: Returns the full-featured modules supported by the agent. - `targeted`: Returns the modules supported by the Targeted agent type - `cloud_optimized`: Returns the modules supported by the Cloud-optimized agent type (Linux only). Note: When `agent_type` is specified, the response includes only modules supported by the selected agent type. When omitted, the endpoint returns the `standard` module list, preserving the default behavior.
- `CreateInstallerDistributionRequest` (object) Installer distribution.
  - `agent_type` (`AgentType`)
  - `agent_version` (string): Specifies the agent version to use for the distribution. - The minimum supported agent version for `targeted` and `cloud_optimized` agent types is 9.4.0. An explicit `agent_version` is required for these agent types; omitting the field or setting it to `latest` results in a 400 error. - Required for all platforms except `android` and `ios`. - For `ecs_fargate` and `caas_embedded` package type, the specified version must meet the tenant's minimum CaaS agent version requirement. - Use the `/public_api/v1/distributions/get_versions` endpoint to retrieve valid values.
  - `description` (string): Description for the distribution package.
  - `endpoint_tags` (`EndpointTags`)
  - `name` (`DistributionName`, required)
  - `package_type` (string, required, enum: standalone, ecs_fargate, serverless, caas_embedded, tanzu): Select the deployment method for your environment. Each JSON object must contain one of the following keywords: - `standalone`: Install the agent directly on Windows, Linux, macOS or mobile devices. When using this, you must include the platform field with one of the following values: `windows`, `linux`, `macos`, `android`, or `ios` - `ecs_fargate`: Deploy the agent on Amazon ECS clusters with EC2 launch types. - `serverless`: Create a serverless distribution. When using this, you must include the yaml_preferences field with the following properties: `runtime` (Node.js or python), `deployment_type` (embedded or layers), `cloud_provider` (aws), and `restrictions_profile` (Serverless restrictions profile ID). - `caas_embedded`: Deploy the agent in CaaS environments. When using this, you must specify the `config_file` (for example, dockerfile content) - `tanzu`: Deploy the agent on Tanzu TAS Diego Cells **Notes:** - When `agent_type` is `targeted`, only the `standalone` package type is supported. - When `agent_type` is `cloud_optimized`, the `standalone`, `kubernetes`, and `helm` package types are supported. - When `agent_type` is `standard`, all package types are supported.
  - `platform` (string, required, enum: windows, linux, macos, android, ios, caas, serverless): Case-insensitive. `serverless` is available only when serverless support is enabled on the tenant. **Note:** - The `targeted` agent type supports `windows`, `macos`, and `linux` platforms. - The `cloud_optimized` agent type supports only `linux` platform.
  - `preferences` (object): Package-specific preferences (for example, serverless: `cloud_provider`, `runtime`, `deployment_type`, `module_type`).
  - `yaml_preferences` (object): Required for `ecs_fargate` and `caas_embedded`; ignored otherwise.
    - `config_file` (string, required): Container task definition or config file content. Validated per package type.
    - `proxy` (array of `Proxy`)
- `DistributionName` (string, minLength 1, maxLength 100): The name of the installation package.
  - (string, minLength 1, maxLength 100): The name of the installation package.
- `EndpointTags` (array of string, items minLength 1, items maxLength 64): List of endpoint tags to associate with the distribution package. Tags must already exist in the system. Items: Must not be empty, whitespace-only, or contain control characters.
  - (array of string, items minLength 1, items maxLength 64): List of endpoint tags to associate with the distribution package. Tags must already exist in the system. Items: Must not be empty, whitespace-only, or contain control characters.
- `Proxy` (string): Proxy address as `host:port`, `ipv4:port` or `[ipv6]:port`.
  - (string): Proxy address as `host:port`, `ipv4:port` or `[ipv6]:port`.

## The CreateDeploymentDistributionRequest object

Schemas:
- `AgentType` (string, enum: targeted, cloud_optimized, standard): Optional. When provided, returns only modules supported by that agent type. - `standard`: Returns the full-featured modules supported by the agent. - `targeted`: Returns the modules supported by the Targeted agent type - `cloud_optimized`: Returns the modules supported by the Cloud-optimized agent type (Linux only). Note: When `agent_type` is specified, the response includes only modules supported by the selected agent type. When omitted, the endpoint returns the `standard` module list, preserving the default behavior.
  - (string, enum: targeted, cloud_optimized, standard): Optional. When provided, returns only modules supported by that agent type. - `standard`: Returns the full-featured modules supported by the agent. - `targeted`: Returns the modules supported by the Targeted agent type - `cloud_optimized`: Returns the modules supported by the Cloud-optimized agent type (Linux only). Note: When `agent_type` is specified, the response includes only modules supported by the selected agent type. When omitted, the endpoint returns the `standard` module list, preserving the default behavior.
- `CreateDeploymentDistributionRequest` (object) Deployment distribution.
  - `agent_type` ()
    - allOf:
      - `AgentType`
  - `agent_version` (string, required): Specifies the container agent version to use for the distribution. The minimum supported agent version for `targeted` and `cloud_optimized` agent types is 9.4.0. An explicit `agent_version` is required for these agent types; omitting the field or setting it to `latest` results in a 400 error. Use the `/public_api/v1/distributions/get_versions` endpoint to retrieve valid values.
  - `cluster_name` (string, maxLength 63, pattern `^[a-z0-9]([a-z0-9-]*[a-z0-9])?$`)
  - `default_namespace` (string, required, minLength 2, maxLength 63, pattern `^[a-z][a-z0-9-]*[a-z]$`): Kubernetes namespace the agent is deployed to.
  - `deployment_platform` (string, required, enum: standard, openshift, gcos, bottlerocket, gke_autopilot): Specifies the deployment platform for the distribution. - **Limitations:** - For `kubernetes` and `helm` package types, `gke_autopilot` is not supported for non-standard agent types. For example, `cloud_optimized` with `gke_autopilot` results in error. - `openshift`, `gcos`, and `bottlerocket` are only supported for `cloud_optimized` agent type.
  - `description` (string, maxLength 255): Description for the distribution package.
  - `endpoint_tags` (`EndpointTags`)
  - `name` (`DistributionName`, required)
  - `node_selector` (object): Kubernetes node selector. Keys: `[prefix/]name` (max 317 chars); values: max 63 chars, alphanumeric with `-_.` inside.
    - (any key: string, maxLength 63, pattern `^([a-zA-Z0-9]([a-zA-Z0-9\-_.]*[a-zA-Z0-9]))?$`)
  - `package_type` (string, required, enum: kubernetes, helm): Select the deployment method for your environment.
  - `proxy` (array of `Proxy`)
  - `run_on_all_nodes` (boolean): Required for `kubernetes` unless `deployment_platform` is set to `gke_autopilot`. Must not be specified for the `helm` or `gke_autopilot`. Cannot be `true` when `run_on_master_node` is `false`.
  - `run_on_master_node` (boolean): Required for `kubernetes` unless `deployment_platform` is set to `gke_autopilot`. Must not be specified for the `helm` or `gke_autopilot`.
- `DistributionName` (string, minLength 1, maxLength 100): The name of the installation package.
  - (string, minLength 1, maxLength 100): The name of the installation package.
- `EndpointTags` (array of string, items minLength 1, items maxLength 64): List of endpoint tags to associate with the distribution package. Tags must already exist in the system. Items: Must not be empty, whitespace-only, or contain control characters.
  - (array of string, items minLength 1, items maxLength 64): List of endpoint tags to associate with the distribution package. Tags must already exist in the system. Items: Must not be empty, whitespace-only, or contain control characters.
- `Proxy` (string): Proxy address as `host:port`, `ipv4:port` or `[ipv6]:port`.
  - (string): Proxy address as `host:port`, `ipv4:port` or `[ipv6]:port`.

## The Artifact object

[only XSIAM XDR]

Schemas:
- `Artifact` (object)
  - `artifact_id` (string): Unique identifier for the artifact
  - `file_name` (string): File name for the artifact
  - `file_sha256` (string): File sha256 for the artifact
  - `file_signature_status` (string): File signature for the artifact
  - `file_wildfire_verdict` (string): File wildfire verdict for the artifact
  - `is_malicous` (boolean): Indicates if the artifact is malicous
  - `is_manual` (boolean): Indicates if the artifact is manual
  - `is_process` (boolean): Indicates if the artifact is related_to_process
  - `low_confidence` (boolean): Indicates the artifact confidence
  - `type` (string): Type of the artifact

[/only]

[only CLOUD]

Schemas:
- `Artifact` (object)
  - `artifact_id` (string): Unique identifier for the artifact
  - `file_name` (string): File name for the artifact
  - `file_sha256` (string): File sha256 for the artifact
  - `file_signature_status` (string): File signature for the artifact
  - `file_wildfire_verdict` (string): File wildfire verdict for the artifact
  - `is_malicious` (boolean): Indicates if the artifact is malicious
  - `is_manual` (boolean): Indicates if the artifact is manual
  - `is_process` (boolean): Indicates if the artifact is related_to_process
  - `low_confidence` (boolean): Indicates the artifact confidence
  - `type` (string): Type of the artifact

[/only]

## The AndFilterForGroups object

Schemas:
- `AndFilterForGroups` (object)
  - `AND` (array of , required): A list of filter conditions and nested `AND`/`OR` filter groups. Groups can be nested to any depth.
    - anyOf:
      - `FilterConditionForGroups`
      - `AndFilterForGroups`
      - `OrFilterForGroups`
- `FilterConditionForGroups` (object)
  - `SEARCH_FIELD` (string, required): The Asset Group field you want to filter. Field names are case-insensitive.
  - `SEARCH_TYPE` (string, required, enum: EQ, NEQ, GT, LT, GTE, LTE, IN, NIN, RLIKE, NRLIKE, WILDCARD, WILDCARD_NOT, CONTAINS, NCONTAINS, IP_MATCH, NIP_MATCH, ARRAY_CONTAINS, ARRAY_NOT_CONTAINS, IS_EMPTY, NIS_EMPTY, REGEX, REGEX_NOT, IPLIST_MATCH, NLISTIP_MATCH, INCIDR, NINCIDR, INCIDR6, NINCIDR6, RANGE, RELATIVE_TIMESTAMP, JSON_IS_NOT_EMPTY, IS, IS_NOT, LIKE_ANY, NOT_LIKE_ANY, JSON_SEARCH, CONTAINS_IN_LIST, NOT_CONTAINS_IN_LIST, ARRAY_LEN_EQ, ARRAY_LEN_NEQ, ARRAY_CONTAINS_NUMBERS, JSON_EQ, JSON_NEQ, JSON_WILDCARD, JSON_WILDCARD_NOT, JSON_GT, JSON_LT, JSON_GTE, JSON_LTE, JSON_CONTAINS, JSON_CONTAINS_NOT, JSON_ARRAY_CONTAINS, JSON_ARRAY_CONTAINS_NOT, JSON_ARRAY_NOT_CONTAINED_IN, JSON_IS_EMPTY): The operator to apply to the `SEARCH_FIELD`. It defines how the `SEARCH_VALUE` is used to evaluate the `SEARCH_FIELD`. Operators are case-insensitive.
  - `SEARCH_VALUE` (required): The value that the `SEARCH_FIELD` is compared to, based on the `SEARCH_TYPE` operator. `SEARCH_VALUE` is required in every condition, including for `IS_EMPTY` and `NIS_EMPTY`.
    - oneOf:
      - (string)
      - (boolean)
      - (integer)
      - (object)
    - (): The value that the `SEARCH_FIELD` is compared to, based on the `SEARCH_TYPE` operator. `SEARCH_VALUE` is required in every condition, including for `IS_EMPTY` and `NIS_EMPTY`.
- `OrFilterForGroups` (object)
  - `OR` (array of , required): A list of filter conditions and nested `AND`/`OR` filter groups. Groups can be nested to any depth.
    - anyOf:
      - `FilterConditionForGroups`
      - `AndFilterForGroups`
      - `OrFilterForGroups`

## The OrFilterForGroups object

Schemas:
- `AndFilterForGroups` (object)
  - `AND` (array of , required): A list of filter conditions and nested `AND`/`OR` filter groups. Groups can be nested to any depth.
    - anyOf:
      - `FilterConditionForGroups`
      - `AndFilterForGroups`
      - `OrFilterForGroups`
- `FilterConditionForGroups` (object)
  - `SEARCH_FIELD` (string, required): The Asset Group field you want to filter. Field names are case-insensitive.
  - `SEARCH_TYPE` (string, required, enum: EQ, NEQ, GT, LT, GTE, LTE, IN, NIN, RLIKE, NRLIKE, WILDCARD, WILDCARD_NOT, CONTAINS, NCONTAINS, IP_MATCH, NIP_MATCH, ARRAY_CONTAINS, ARRAY_NOT_CONTAINS, IS_EMPTY, NIS_EMPTY, REGEX, REGEX_NOT, IPLIST_MATCH, NLISTIP_MATCH, INCIDR, NINCIDR, INCIDR6, NINCIDR6, RANGE, RELATIVE_TIMESTAMP, JSON_IS_NOT_EMPTY, IS, IS_NOT, LIKE_ANY, NOT_LIKE_ANY, JSON_SEARCH, CONTAINS_IN_LIST, NOT_CONTAINS_IN_LIST, ARRAY_LEN_EQ, ARRAY_LEN_NEQ, ARRAY_CONTAINS_NUMBERS, JSON_EQ, JSON_NEQ, JSON_WILDCARD, JSON_WILDCARD_NOT, JSON_GT, JSON_LT, JSON_GTE, JSON_LTE, JSON_CONTAINS, JSON_CONTAINS_NOT, JSON_ARRAY_CONTAINS, JSON_ARRAY_CONTAINS_NOT, JSON_ARRAY_NOT_CONTAINED_IN, JSON_IS_EMPTY): The operator to apply to the `SEARCH_FIELD`. It defines how the `SEARCH_VALUE` is used to evaluate the `SEARCH_FIELD`. Operators are case-insensitive.
  - `SEARCH_VALUE` (required): The value that the `SEARCH_FIELD` is compared to, based on the `SEARCH_TYPE` operator. `SEARCH_VALUE` is required in every condition, including for `IS_EMPTY` and `NIS_EMPTY`.
    - oneOf:
      - (string)
      - (boolean)
      - (integer)
      - (object)
    - (): The value that the `SEARCH_FIELD` is compared to, based on the `SEARCH_TYPE` operator. `SEARCH_VALUE` is required in every condition, including for `IS_EMPTY` and `NIS_EMPTY`.
- `OrFilterForGroups` (object)
  - `OR` (array of , required): A list of filter conditions and nested `AND`/`OR` filter groups. Groups can be nested to any depth.
    - anyOf:
      - `FilterConditionForGroups`
      - `AndFilterForGroups`
      - `OrFilterForGroups`

## The AndFilter object

Schemas:
- `AndFilter` (object)
  - `AND` (array of , required): A list of filter conditions and nested `AND`/`OR` filter groups. Groups can be nested to any depth.
    - anyOf:
      - `FilterCondition`
      - `AndFilter`
      - `OrFilter`
- `FilterCondition` (object)
  - `SEARCH_FIELD` (string, required): The field you want to filter. Field names are case-insensitive. Only fields marked as filterable by `GET /public_api/v1/assets/schema` are supported. Any other field returns an error.
  - `SEARCH_TYPE` (string, required, enum: EQ, NEQ, GT, LT, GTE, LTE, IN, NIN, RLIKE, NRLIKE, WILDCARD, WILDCARD_NOT, CONTAINS, NCONTAINS, IP_MATCH, NIP_MATCH, ARRAY_CONTAINS, ARRAY_NOT_CONTAINS, IS_EMPTY, NIS_EMPTY, REGEX, REGEX_NOT, IPLIST_MATCH, NLISTIP_MATCH, INCIDR, NINCIDR, INCIDR6, NINCIDR6, RANGE, RELATIVE_TIMESTAMP, JSON_IS_NOT_EMPTY, IS, IS_NOT, LIKE_ANY, NOT_LIKE_ANY, JSON_SEARCH, CONTAINS_IN_LIST, NOT_CONTAINS_IN_LIST, ARRAY_LEN_EQ, ARRAY_LEN_NEQ, ARRAY_CONTAINS_NUMBERS, JSON_EQ, JSON_NEQ, JSON_WILDCARD, JSON_WILDCARD_NOT, JSON_GT, JSON_LT, JSON_GTE, JSON_LTE, JSON_CONTAINS, JSON_CONTAINS_NOT, JSON_ARRAY_CONTAINS, JSON_ARRAY_CONTAINS_NOT, JSON_ARRAY_NOT_CONTAINED_IN, JSON_IS_EMPTY): The operator to apply to the `SEARCH_FIELD`. It defines how the `SEARCH_VALUE` is used to evaluate the `SEARCH_FIELD`. Operators are case-insensitive.
  - `SEARCH_VALUE` (required): The value that the `SEARCH_FIELD` is compared to, based on the `SEARCH_TYPE` operator. Can be a string, boolean, integer, or object. For example, to match a tag with `JSON_WILDCARD`, use `{"key": "owner", "value": "test"}`. `SEARCH_VALUE` is required in every condition, including for operators that ignore it, such as `IS_EMPTY` and `NIS_EMPTY`. For these operators, use any placeholder value, for example `"<No Value>"`. For ENUM fields, the value is case-insensitive and must be one of the values returned by `GET /public_api/v1/assets/enum/{field_name}`.
    - oneOf:
      - (string)
      - (boolean)
      - (integer)
      - (object)
    - (): The value that the `SEARCH_FIELD` is compared to, based on the `SEARCH_TYPE` operator. Can be a string, boolean, integer, or object. For example, to match a tag with `JSON_WILDCARD`, use `{"key": "owner", "value": "test"}`. `SEARCH_VALUE` is required in every condition, including for operators that ignore it, such as `IS_EMPTY` and `NIS_EMPTY`. For these operators, use any placeholder value, for example `"<No Value>"`. For ENUM fields, the value is case-insensitive and must be one of the values returned by `GET /public_api/v1/assets/enum/{field_name}`.
- `OrFilter` (object)
  - `OR` (array of , required): A list of filter conditions and nested `AND`/`OR` filter groups. Groups can be nested to any depth.
    - anyOf:
      - `FilterCondition`
      - `AndFilter`
      - `OrFilter`

## The OrFilter object

Schemas:
- `AndFilter` (object)
  - `AND` (array of , required): A list of filter conditions and nested `AND`/`OR` filter groups. Groups can be nested to any depth.
    - anyOf:
      - `FilterCondition`
      - `AndFilter`
      - `OrFilter`
- `FilterCondition` (object)
  - `SEARCH_FIELD` (string, required): The field you want to filter. Field names are case-insensitive. Only fields marked as filterable by `GET /public_api/v1/assets/schema` are supported. Any other field returns an error.
  - `SEARCH_TYPE` (string, required, enum: EQ, NEQ, GT, LT, GTE, LTE, IN, NIN, RLIKE, NRLIKE, WILDCARD, WILDCARD_NOT, CONTAINS, NCONTAINS, IP_MATCH, NIP_MATCH, ARRAY_CONTAINS, ARRAY_NOT_CONTAINS, IS_EMPTY, NIS_EMPTY, REGEX, REGEX_NOT, IPLIST_MATCH, NLISTIP_MATCH, INCIDR, NINCIDR, INCIDR6, NINCIDR6, RANGE, RELATIVE_TIMESTAMP, JSON_IS_NOT_EMPTY, IS, IS_NOT, LIKE_ANY, NOT_LIKE_ANY, JSON_SEARCH, CONTAINS_IN_LIST, NOT_CONTAINS_IN_LIST, ARRAY_LEN_EQ, ARRAY_LEN_NEQ, ARRAY_CONTAINS_NUMBERS, JSON_EQ, JSON_NEQ, JSON_WILDCARD, JSON_WILDCARD_NOT, JSON_GT, JSON_LT, JSON_GTE, JSON_LTE, JSON_CONTAINS, JSON_CONTAINS_NOT, JSON_ARRAY_CONTAINS, JSON_ARRAY_CONTAINS_NOT, JSON_ARRAY_NOT_CONTAINED_IN, JSON_IS_EMPTY): The operator to apply to the `SEARCH_FIELD`. It defines how the `SEARCH_VALUE` is used to evaluate the `SEARCH_FIELD`. Operators are case-insensitive.
  - `SEARCH_VALUE` (required): The value that the `SEARCH_FIELD` is compared to, based on the `SEARCH_TYPE` operator. Can be a string, boolean, integer, or object. For example, to match a tag with `JSON_WILDCARD`, use `{"key": "owner", "value": "test"}`. `SEARCH_VALUE` is required in every condition, including for operators that ignore it, such as `IS_EMPTY` and `NIS_EMPTY`. For these operators, use any placeholder value, for example `"<No Value>"`. For ENUM fields, the value is case-insensitive and must be one of the values returned by `GET /public_api/v1/assets/enum/{field_name}`.
    - oneOf:
      - (string)
      - (boolean)
      - (integer)
      - (object)
    - (): The value that the `SEARCH_FIELD` is compared to, based on the `SEARCH_TYPE` operator. Can be a string, boolean, integer, or object. For example, to match a tag with `JSON_WILDCARD`, use `{"key": "owner", "value": "test"}`. `SEARCH_VALUE` is required in every condition, including for operators that ignore it, such as `IS_EMPTY` and `NIS_EMPTY`. For these operators, use any placeholder value, for example `"<No Value>"`. For ENUM fields, the value is case-insensitive and must be one of the values returned by `GET /public_api/v1/assets/enum/{field_name}`.
- `OrFilter` (object)
  - `OR` (array of , required): A list of filter conditions and nested `AND`/`OR` filter groups. Groups can be nested to any depth.
    - anyOf:
      - `FilterCondition`
      - `AndFilter`
      - `OrFilter`

## The Sort object

Schemas:
- `Sort` (array of `SortObject`)
  - (array of `SortObject`)
- `SortObject` (object)
  - `FIELD` (string, required): The field according to which you want the results to be sorted. Must be a sortable field.
  - `ORDER` (string, enum: DESC, ASC): Sort order. Valid values include: - `ASC` (ascending order) - `DESC` (descending order) Default: `DESC`.

## The SortForGroups object

Schemas:
- `SortForGroups` (array of `SortObjectForGroups`)
  - (array of `SortObjectForGroups`)
- `SortObjectForGroups` (object)
  - `FIELD` (string, required)
  - `ORDER` (string, enum: DESC, ASC): Sort order. Default: `DESC`.

## The SortObjectForGroups object

Schemas:
- `SortObjectForGroups` (object)
  - `FIELD` (string, required)
  - `ORDER` (string, enum: DESC, ASC): Sort order. Default: `DESC`.

## The SortObject object

Schemas:
- `SortObject` (object)
  - `FIELD` (string, required): The field according to which you want the results to be sorted. Must be a sortable field.
  - `ORDER` (string, enum: DESC, ASC): Sort order. Valid values include: - `ASC` (ascending order) - `DESC` (descending order) Default: `DESC`.

## The FilterCondition object

Schemas:
- `FilterCondition` (object)
  - `SEARCH_FIELD` (string, required): The field you want to filter. Field names are case-insensitive. Only fields marked as filterable by `GET /public_api/v1/assets/schema` are supported. Any other field returns an error.
  - `SEARCH_TYPE` (string, required, enum: EQ, NEQ, GT, LT, GTE, LTE, IN, NIN, RLIKE, NRLIKE, WILDCARD, WILDCARD_NOT, CONTAINS, NCONTAINS, IP_MATCH, NIP_MATCH, ARRAY_CONTAINS, ARRAY_NOT_CONTAINS, IS_EMPTY, NIS_EMPTY, REGEX, REGEX_NOT, IPLIST_MATCH, NLISTIP_MATCH, INCIDR, NINCIDR, INCIDR6, NINCIDR6, RANGE, RELATIVE_TIMESTAMP, JSON_IS_NOT_EMPTY, IS, IS_NOT, LIKE_ANY, NOT_LIKE_ANY, JSON_SEARCH, CONTAINS_IN_LIST, NOT_CONTAINS_IN_LIST, ARRAY_LEN_EQ, ARRAY_LEN_NEQ, ARRAY_CONTAINS_NUMBERS, JSON_EQ, JSON_NEQ, JSON_WILDCARD, JSON_WILDCARD_NOT, JSON_GT, JSON_LT, JSON_GTE, JSON_LTE, JSON_CONTAINS, JSON_CONTAINS_NOT, JSON_ARRAY_CONTAINS, JSON_ARRAY_CONTAINS_NOT, JSON_ARRAY_NOT_CONTAINED_IN, JSON_IS_EMPTY): The operator to apply to the `SEARCH_FIELD`. It defines how the `SEARCH_VALUE` is used to evaluate the `SEARCH_FIELD`. Operators are case-insensitive.
  - `SEARCH_VALUE` (required): The value that the `SEARCH_FIELD` is compared to, based on the `SEARCH_TYPE` operator. Can be a string, boolean, integer, or object. For example, to match a tag with `JSON_WILDCARD`, use `{"key": "owner", "value": "test"}`. `SEARCH_VALUE` is required in every condition, including for operators that ignore it, such as `IS_EMPTY` and `NIS_EMPTY`. For these operators, use any placeholder value, for example `"<No Value>"`. For ENUM fields, the value is case-insensitive and must be one of the values returned by `GET /public_api/v1/assets/enum/{field_name}`.
    - oneOf:
      - (string)
      - (boolean)
      - (integer)
      - (object)
    - (): The value that the `SEARCH_FIELD` is compared to, based on the `SEARCH_TYPE` operator. Can be a string, boolean, integer, or object. For example, to match a tag with `JSON_WILDCARD`, use `{"key": "owner", "value": "test"}`. `SEARCH_VALUE` is required in every condition, including for operators that ignore it, such as `IS_EMPTY` and `NIS_EMPTY`. For these operators, use any placeholder value, for example `"<No Value>"`. For ENUM fields, the value is case-insensitive and must be one of the values returned by `GET /public_api/v1/assets/enum/{field_name}`.

## The FilterConditionForGroups object

Schemas:
- `FilterConditionForGroups` (object)
  - `SEARCH_FIELD` (string, required): The Asset Group field you want to filter. Field names are case-insensitive.
  - `SEARCH_TYPE` (string, required, enum: EQ, NEQ, GT, LT, GTE, LTE, IN, NIN, RLIKE, NRLIKE, WILDCARD, WILDCARD_NOT, CONTAINS, NCONTAINS, IP_MATCH, NIP_MATCH, ARRAY_CONTAINS, ARRAY_NOT_CONTAINS, IS_EMPTY, NIS_EMPTY, REGEX, REGEX_NOT, IPLIST_MATCH, NLISTIP_MATCH, INCIDR, NINCIDR, INCIDR6, NINCIDR6, RANGE, RELATIVE_TIMESTAMP, JSON_IS_NOT_EMPTY, IS, IS_NOT, LIKE_ANY, NOT_LIKE_ANY, JSON_SEARCH, CONTAINS_IN_LIST, NOT_CONTAINS_IN_LIST, ARRAY_LEN_EQ, ARRAY_LEN_NEQ, ARRAY_CONTAINS_NUMBERS, JSON_EQ, JSON_NEQ, JSON_WILDCARD, JSON_WILDCARD_NOT, JSON_GT, JSON_LT, JSON_GTE, JSON_LTE, JSON_CONTAINS, JSON_CONTAINS_NOT, JSON_ARRAY_CONTAINS, JSON_ARRAY_CONTAINS_NOT, JSON_ARRAY_NOT_CONTAINED_IN, JSON_IS_EMPTY): The operator to apply to the `SEARCH_FIELD`. It defines how the `SEARCH_VALUE` is used to evaluate the `SEARCH_FIELD`. Operators are case-insensitive.
  - `SEARCH_VALUE` (required): The value that the `SEARCH_FIELD` is compared to, based on the `SEARCH_TYPE` operator. `SEARCH_VALUE` is required in every condition, including for `IS_EMPTY` and `NIS_EMPTY`.
    - oneOf:
      - (string)
      - (boolean)
      - (integer)
      - (object)
    - (): The value that the `SEARCH_FIELD` is compared to, based on the `SEARCH_TYPE` operator. `SEARCH_VALUE` is required in every condition, including for `IS_EMPTY` and `NIS_EMPTY`.

## The AssetGroup object

Schemas:
- `AndFilter` (object)
  - `AND` (array of , required): A list of filter conditions and nested `AND`/`OR` filter groups. Groups can be nested to any depth.
    - anyOf:
      - `FilterCondition`
      - `AndFilter`
      - `OrFilter`
- `AssetGroup` (object)
  - `group_description` (string): Add an optional description to clarify the purpose of the Asset Group. Default: empty string.
  - `group_name` (string, required): Asset Group name. Must be unique.
  - `group_type` (string, required, enum: Dynamic, Static): The type of Asset Group. Valid values include: - `Dynamic`: Assets grouped using filters. Any asset that meets the defined criteria is included. - `Static`: Manually add individual assets to be included in a group. Specify the assets in `membership_predicate`, for example by filtering on `xdm.asset.id`.
  - `membership_predicate` (required): Define the filter conditions for selecting which assets are included in the Asset Group. Required for both dynamic and static groups. Use an `AND` or `OR` object. Groups can be nested to any depth.
    - anyOf:
      - `AndFilter`
      - `OrFilter`
    - (): Define the filter conditions for selecting which assets are included in the Asset Group. Required for both dynamic and static groups. Use an `AND` or `OR` object. Groups can be nested to any depth.
- `FilterCondition` (object)
  - `SEARCH_FIELD` (string, required): The field you want to filter. Field names are case-insensitive. Only fields marked as filterable by `GET /public_api/v1/assets/schema` are supported. Any other field returns an error.
  - `SEARCH_TYPE` (string, required, enum: EQ, NEQ, GT, LT, GTE, LTE, IN, NIN, RLIKE, NRLIKE, WILDCARD, WILDCARD_NOT, CONTAINS, NCONTAINS, IP_MATCH, NIP_MATCH, ARRAY_CONTAINS, ARRAY_NOT_CONTAINS, IS_EMPTY, NIS_EMPTY, REGEX, REGEX_NOT, IPLIST_MATCH, NLISTIP_MATCH, INCIDR, NINCIDR, INCIDR6, NINCIDR6, RANGE, RELATIVE_TIMESTAMP, JSON_IS_NOT_EMPTY, IS, IS_NOT, LIKE_ANY, NOT_LIKE_ANY, JSON_SEARCH, CONTAINS_IN_LIST, NOT_CONTAINS_IN_LIST, ARRAY_LEN_EQ, ARRAY_LEN_NEQ, ARRAY_CONTAINS_NUMBERS, JSON_EQ, JSON_NEQ, JSON_WILDCARD, JSON_WILDCARD_NOT, JSON_GT, JSON_LT, JSON_GTE, JSON_LTE, JSON_CONTAINS, JSON_CONTAINS_NOT, JSON_ARRAY_CONTAINS, JSON_ARRAY_CONTAINS_NOT, JSON_ARRAY_NOT_CONTAINED_IN, JSON_IS_EMPTY): The operator to apply to the `SEARCH_FIELD`. It defines how the `SEARCH_VALUE` is used to evaluate the `SEARCH_FIELD`. Operators are case-insensitive.
  - `SEARCH_VALUE` (required): The value that the `SEARCH_FIELD` is compared to, based on the `SEARCH_TYPE` operator. Can be a string, boolean, integer, or object. For example, to match a tag with `JSON_WILDCARD`, use `{"key": "owner", "value": "test"}`. `SEARCH_VALUE` is required in every condition, including for operators that ignore it, such as `IS_EMPTY` and `NIS_EMPTY`. For these operators, use any placeholder value, for example `"<No Value>"`. For ENUM fields, the value is case-insensitive and must be one of the values returned by `GET /public_api/v1/assets/enum/{field_name}`.
    - oneOf:
      - (string)
      - (boolean)
      - (integer)
      - (object)
    - (): The value that the `SEARCH_FIELD` is compared to, based on the `SEARCH_TYPE` operator. Can be a string, boolean, integer, or object. For example, to match a tag with `JSON_WILDCARD`, use `{"key": "owner", "value": "test"}`. `SEARCH_VALUE` is required in every condition, including for operators that ignore it, such as `IS_EMPTY` and `NIS_EMPTY`. For these operators, use any placeholder value, for example `"<No Value>"`. For ENUM fields, the value is case-insensitive and must be one of the values returned by `GET /public_api/v1/assets/enum/{field_name}`.
- `OrFilter` (object)
  - `OR` (array of , required): A list of filter conditions and nested `AND`/`OR` filter groups. Groups can be nested to any depth.
    - anyOf:
      - `FilterCondition`
      - `AndFilter`
      - `OrFilter`

## The GenericErrorResponse object

Schemas:
- `GenericErrorResponse` (object)
  - `err_code` (integer)
  - `err_extra` (string)
  - `err_msg` (string)

## The NotFoundErrorResponse object

Schemas:
- `NotFoundErrorResponse` (object)
  - `err_code` (integer)
  - `err_extra` (string)
  - `err_msg` (string)

## The UnauthorizedErrorResponse object

Schemas:
- `UnauthorizedErrorResponse` (object)
  - `err_code` (integer)
  - `err_extra` (string)
  - `err_msg` (string)

## The GenericAssetGroupsResponse object

Schemas:
- `GenericAssetGroupsResponse` (object)
  - `reply` (`GenericAssetGroupsResponse_reply`)
- `GenericAssetGroupsResponse_reply` (object)
  - `data` (`GenericAssetGroupsResponse_reply_data`)
- `GenericAssetGroupsResponse_reply_data` (object)
  - `success` (boolean)

## The CreateAssetGroupResponse object

Schemas:
- `CreateAssetGroupResponse` (object)
  - `reply` (`CreateAssetGroupResponse_reply`)
- `CreateAssetGroupResponse_reply` (object)
  - `data` (`CreateAssetGroupResponse_reply_data`)
- `CreateAssetGroupResponse_reply_data` (object)
  - `asset_group_id` (integer): ID of the new Asset Group
  - `success` (boolean): Whether the Asset Group creation was successful

## The GenericApiResponse object

Schemas:
- `GenericApiResponse` (object)
  - `reply` (`GenericApiResponse_reply`)
- `GenericApiResponse_reply` (object)
  - `data` (array of object)
  - `metadata` (`GenericApiResponse_reply_metadata`)
- `GenericApiResponse_reply_metadata` (object)
  - `filter_count` (integer)
  - `total_count` (integer)

## The SchemaField object

Schemas:
- `SchemaField` (object)
  - `data_type` (string, enum: TEXT, ENUM, INT, JSON, BOOLEAN, TIMESTAMP, FLOAT): Data type
  - `field_name` (string): Data model field name
  - `field_pretty_name` (string): Data model pretty field name

## The EnumField object

Schemas:
- `EnumField` (object)
  - `NAME` (string)
  - `PRETTY_NAME` (string)

## The GetSchemaResponse object

Schemas:
- `GetSchemaResponse` (object)
  - `reply` (`GetSchemaResponse_reply`)
- `GetSchemaResponse_reply` (object)
  - `data` (array of `SchemaField`)
- `SchemaField` (object)
  - `data_type` (string, enum: TEXT, ENUM, INT, JSON, BOOLEAN, TIMESTAMP, FLOAT): Data type
  - `field_name` (string): Data model field name
  - `field_pretty_name` (string): Data model pretty field name

## The EnumValuesResponse object

Schemas:
- `EnumField` (object)
  - `NAME` (string)
  - `PRETTY_NAME` (string)
- `EnumValuesResponse` (object)
  - `reply` (`EnumValuesResponse_reply`)
- `EnumValuesResponse_reply` (object)
  - `data` (array of `EnumField`)

## The assets\_body object

Schemas:
- `AndFilter` (object)
  - `AND` (array of , required): A list of filter conditions and nested `AND`/`OR` filter groups. Groups can be nested to any depth.
    - anyOf:
      - `FilterCondition`
      - `AndFilter`
      - `OrFilter`
- `FilterCondition` (object)
  - `SEARCH_FIELD` (string, required): The field you want to filter. Field names are case-insensitive. Only fields marked as filterable by `GET /public_api/v1/assets/schema` are supported. Any other field returns an error.
  - `SEARCH_TYPE` (string, required, enum: EQ, NEQ, GT, LT, GTE, LTE, IN, NIN, RLIKE, NRLIKE, WILDCARD, WILDCARD_NOT, CONTAINS, NCONTAINS, IP_MATCH, NIP_MATCH, ARRAY_CONTAINS, ARRAY_NOT_CONTAINS, IS_EMPTY, NIS_EMPTY, REGEX, REGEX_NOT, IPLIST_MATCH, NLISTIP_MATCH, INCIDR, NINCIDR, INCIDR6, NINCIDR6, RANGE, RELATIVE_TIMESTAMP, JSON_IS_NOT_EMPTY, IS, IS_NOT, LIKE_ANY, NOT_LIKE_ANY, JSON_SEARCH, CONTAINS_IN_LIST, NOT_CONTAINS_IN_LIST, ARRAY_LEN_EQ, ARRAY_LEN_NEQ, ARRAY_CONTAINS_NUMBERS, JSON_EQ, JSON_NEQ, JSON_WILDCARD, JSON_WILDCARD_NOT, JSON_GT, JSON_LT, JSON_GTE, JSON_LTE, JSON_CONTAINS, JSON_CONTAINS_NOT, JSON_ARRAY_CONTAINS, JSON_ARRAY_CONTAINS_NOT, JSON_ARRAY_NOT_CONTAINED_IN, JSON_IS_EMPTY): The operator to apply to the `SEARCH_FIELD`. It defines how the `SEARCH_VALUE` is used to evaluate the `SEARCH_FIELD`. Operators are case-insensitive.
  - `SEARCH_VALUE` (required): The value that the `SEARCH_FIELD` is compared to, based on the `SEARCH_TYPE` operator. Can be a string, boolean, integer, or object. For example, to match a tag with `JSON_WILDCARD`, use `{"key": "owner", "value": "test"}`. `SEARCH_VALUE` is required in every condition, including for operators that ignore it, such as `IS_EMPTY` and `NIS_EMPTY`. For these operators, use any placeholder value, for example `"<No Value>"`. For ENUM fields, the value is case-insensitive and must be one of the values returned by `GET /public_api/v1/assets/enum/{field_name}`.
    - oneOf:
      - (string)
      - (boolean)
      - (integer)
      - (object)
    - (): The value that the `SEARCH_FIELD` is compared to, based on the `SEARCH_TYPE` operator. Can be a string, boolean, integer, or object. For example, to match a tag with `JSON_WILDCARD`, use `{"key": "owner", "value": "test"}`. `SEARCH_VALUE` is required in every condition, including for operators that ignore it, such as `IS_EMPTY` and `NIS_EMPTY`. For these operators, use any placeholder value, for example `"<No Value>"`. For ENUM fields, the value is case-insensitive and must be one of the values returned by `GET /public_api/v1/assets/enum/{field_name}`.
- `OrFilter` (object)
  - `OR` (array of , required): A list of filter conditions and nested `AND`/`OR` filter groups. Groups can be nested to any depth.
    - anyOf:
      - `FilterCondition`
      - `AndFilter`
      - `OrFilter`
- `Sort` (array of `SortObject`)
  - (array of `SortObject`)
- `SortObject` (object)
  - `FIELD` (string, required): The field according to which you want the results to be sorted. Must be a sortable field.
  - `ORDER` (string, enum: DESC, ASC): Sort order. Valid values include: - `ASC` (ascending order) - `DESC` (descending order) Default: `DESC`.
- `assets_body` (object)
  - `request_data` (object)
    - `filters` (): Filter the assets. Use an `AND` or `OR` object. Groups can be nested to any depth.
      - anyOf:
        - `AndFilter`
        - `OrFilter`
      - (): Filter the assets. Use an `AND` or `OR` object. Groups can be nested to any depth.
    - `on_demand_fields` (array of string): A list of additional fields to return. Must be a list. If omitted, the normalized asset fields are returned. If you send a list, include `xdm.asset.owners` to get the owners.
    - `search_from` (integer): An integer representing the starting offset within the query result set from which you want assets returned. Default: `0`.
    - `search_to` (integer): An integer representing the end offset within the result set after which you do not want assets returned. <br />Assets in the asset inventory that are indexed higher than this value are not returned in the final results set. <br />`search_to` minus `search_from` cannot exceed 1,000. If omitted, defaults to `search_from` + 1,000.
    - `sort` (`Sort`)

## The assetgroups\_body object

Schemas:
- `AndFilterForGroups` (object)
  - `AND` (array of , required): A list of filter conditions and nested `AND`/`OR` filter groups. Groups can be nested to any depth.
    - anyOf:
      - `FilterConditionForGroups`
      - `AndFilterForGroups`
      - `OrFilterForGroups`
- `FilterConditionForGroups` (object)
  - `SEARCH_FIELD` (string, required): The Asset Group field you want to filter. Field names are case-insensitive.
  - `SEARCH_TYPE` (string, required, enum: EQ, NEQ, GT, LT, GTE, LTE, IN, NIN, RLIKE, NRLIKE, WILDCARD, WILDCARD_NOT, CONTAINS, NCONTAINS, IP_MATCH, NIP_MATCH, ARRAY_CONTAINS, ARRAY_NOT_CONTAINS, IS_EMPTY, NIS_EMPTY, REGEX, REGEX_NOT, IPLIST_MATCH, NLISTIP_MATCH, INCIDR, NINCIDR, INCIDR6, NINCIDR6, RANGE, RELATIVE_TIMESTAMP, JSON_IS_NOT_EMPTY, IS, IS_NOT, LIKE_ANY, NOT_LIKE_ANY, JSON_SEARCH, CONTAINS_IN_LIST, NOT_CONTAINS_IN_LIST, ARRAY_LEN_EQ, ARRAY_LEN_NEQ, ARRAY_CONTAINS_NUMBERS, JSON_EQ, JSON_NEQ, JSON_WILDCARD, JSON_WILDCARD_NOT, JSON_GT, JSON_LT, JSON_GTE, JSON_LTE, JSON_CONTAINS, JSON_CONTAINS_NOT, JSON_ARRAY_CONTAINS, JSON_ARRAY_CONTAINS_NOT, JSON_ARRAY_NOT_CONTAINED_IN, JSON_IS_EMPTY): The operator to apply to the `SEARCH_FIELD`. It defines how the `SEARCH_VALUE` is used to evaluate the `SEARCH_FIELD`. Operators are case-insensitive.
  - `SEARCH_VALUE` (required): The value that the `SEARCH_FIELD` is compared to, based on the `SEARCH_TYPE` operator. `SEARCH_VALUE` is required in every condition, including for `IS_EMPTY` and `NIS_EMPTY`.
    - oneOf:
      - (string)
      - (boolean)
      - (integer)
      - (object)
    - (): The value that the `SEARCH_FIELD` is compared to, based on the `SEARCH_TYPE` operator. `SEARCH_VALUE` is required in every condition, including for `IS_EMPTY` and `NIS_EMPTY`.
- `OrFilterForGroups` (object)
  - `OR` (array of , required): A list of filter conditions and nested `AND`/`OR` filter groups. Groups can be nested to any depth.
    - anyOf:
      - `FilterConditionForGroups`
      - `AndFilterForGroups`
      - `OrFilterForGroups`
- `SortForGroups` (array of `SortObjectForGroups`)
  - (array of `SortObjectForGroups`)
- `SortObjectForGroups` (object)
  - `FIELD` (string, required)
  - `ORDER` (string, enum: DESC, ASC): Sort order. Default: `DESC`.
- `assetgroups_body` (object)
  - `request_data` (object)
    - `filters` (): Filter the Asset Groups. Use an `AND` or `OR` object. Groups can be nested to any depth.
      - oneOf:
        - `AndFilterForGroups`
        - `OrFilterForGroups`
      - (): Filter the Asset Groups. Use an `AND` or `OR` object. Groups can be nested to any depth.
    - `search_from` (integer): The starting offset within the result set. Default: `0`.
    - `search_to` (integer): The end offset within the result set. `search_to` minus `search_from` cannot exceed 1,000. If omitted, defaults to `search_from` + 1,000.
    - `sort` (`SortForGroups`)

## The assetgroups\_create\_body object

Schemas:
- `AndFilter` (object)
  - `AND` (array of , required): A list of filter conditions and nested `AND`/`OR` filter groups. Groups can be nested to any depth.
    - anyOf:
      - `FilterCondition`
      - `AndFilter`
      - `OrFilter`
- `AssetGroup` (object)
  - `group_description` (string): Add an optional description to clarify the purpose of the Asset Group. Default: empty string.
  - `group_name` (string, required): Asset Group name. Must be unique.
  - `group_type` (string, required, enum: Dynamic, Static): The type of Asset Group. Valid values include: - `Dynamic`: Assets grouped using filters. Any asset that meets the defined criteria is included. - `Static`: Manually add individual assets to be included in a group. Specify the assets in `membership_predicate`, for example by filtering on `xdm.asset.id`.
  - `membership_predicate` (required): Define the filter conditions for selecting which assets are included in the Asset Group. Required for both dynamic and static groups. Use an `AND` or `OR` object. Groups can be nested to any depth.
    - anyOf:
      - `AndFilter`
      - `OrFilter`
    - (): Define the filter conditions for selecting which assets are included in the Asset Group. Required for both dynamic and static groups. Use an `AND` or `OR` object. Groups can be nested to any depth.
- `FilterCondition` (object)
  - `SEARCH_FIELD` (string, required): The field you want to filter. Field names are case-insensitive. Only fields marked as filterable by `GET /public_api/v1/assets/schema` are supported. Any other field returns an error.
  - `SEARCH_TYPE` (string, required, enum: EQ, NEQ, GT, LT, GTE, LTE, IN, NIN, RLIKE, NRLIKE, WILDCARD, WILDCARD_NOT, CONTAINS, NCONTAINS, IP_MATCH, NIP_MATCH, ARRAY_CONTAINS, ARRAY_NOT_CONTAINS, IS_EMPTY, NIS_EMPTY, REGEX, REGEX_NOT, IPLIST_MATCH, NLISTIP_MATCH, INCIDR, NINCIDR, INCIDR6, NINCIDR6, RANGE, RELATIVE_TIMESTAMP, JSON_IS_NOT_EMPTY, IS, IS_NOT, LIKE_ANY, NOT_LIKE_ANY, JSON_SEARCH, CONTAINS_IN_LIST, NOT_CONTAINS_IN_LIST, ARRAY_LEN_EQ, ARRAY_LEN_NEQ, ARRAY_CONTAINS_NUMBERS, JSON_EQ, JSON_NEQ, JSON_WILDCARD, JSON_WILDCARD_NOT, JSON_GT, JSON_LT, JSON_GTE, JSON_LTE, JSON_CONTAINS, JSON_CONTAINS_NOT, JSON_ARRAY_CONTAINS, JSON_ARRAY_CONTAINS_NOT, JSON_ARRAY_NOT_CONTAINED_IN, JSON_IS_EMPTY): The operator to apply to the `SEARCH_FIELD`. It defines how the `SEARCH_VALUE` is used to evaluate the `SEARCH_FIELD`. Operators are case-insensitive.
  - `SEARCH_VALUE` (required): The value that the `SEARCH_FIELD` is compared to, based on the `SEARCH_TYPE` operator. Can be a string, boolean, integer, or object. For example, to match a tag with `JSON_WILDCARD`, use `{"key": "owner", "value": "test"}`. `SEARCH_VALUE` is required in every condition, including for operators that ignore it, such as `IS_EMPTY` and `NIS_EMPTY`. For these operators, use any placeholder value, for example `"<No Value>"`. For ENUM fields, the value is case-insensitive and must be one of the values returned by `GET /public_api/v1/assets/enum/{field_name}`.
    - oneOf:
      - (string)
      - (boolean)
      - (integer)
      - (object)
    - (): The value that the `SEARCH_FIELD` is compared to, based on the `SEARCH_TYPE` operator. Can be a string, boolean, integer, or object. For example, to match a tag with `JSON_WILDCARD`, use `{"key": "owner", "value": "test"}`. `SEARCH_VALUE` is required in every condition, including for operators that ignore it, such as `IS_EMPTY` and `NIS_EMPTY`. For these operators, use any placeholder value, for example `"<No Value>"`. For ENUM fields, the value is case-insensitive and must be one of the values returned by `GET /public_api/v1/assets/enum/{field_name}`.
- `OrFilter` (object)
  - `OR` (array of , required): A list of filter conditions and nested `AND`/`OR` filter groups. Groups can be nested to any depth.
    - anyOf:
      - `FilterCondition`
      - `AndFilter`
      - `OrFilter`
- `assetgroups_create_body` (object)
  - `request_data` (object, required)
    - `asset_group` (`AssetGroup`, required)

## The update\_group\_id\_body object

Schemas:
- `AndFilter` (object)
  - `AND` (array of , required): A list of filter conditions and nested `AND`/`OR` filter groups. Groups can be nested to any depth.
    - anyOf:
      - `FilterCondition`
      - `AndFilter`
      - `OrFilter`
- `AssetGroup` (object)
  - `group_description` (string): Add an optional description to clarify the purpose of the Asset Group. Default: empty string.
  - `group_name` (string, required): Asset Group name. Must be unique.
  - `group_type` (string, required, enum: Dynamic, Static): The type of Asset Group. Valid values include: - `Dynamic`: Assets grouped using filters. Any asset that meets the defined criteria is included. - `Static`: Manually add individual assets to be included in a group. Specify the assets in `membership_predicate`, for example by filtering on `xdm.asset.id`.
  - `membership_predicate` (required): Define the filter conditions for selecting which assets are included in the Asset Group. Required for both dynamic and static groups. Use an `AND` or `OR` object. Groups can be nested to any depth.
    - anyOf:
      - `AndFilter`
      - `OrFilter`
    - (): Define the filter conditions for selecting which assets are included in the Asset Group. Required for both dynamic and static groups. Use an `AND` or `OR` object. Groups can be nested to any depth.
- `FilterCondition` (object)
  - `SEARCH_FIELD` (string, required): The field you want to filter. Field names are case-insensitive. Only fields marked as filterable by `GET /public_api/v1/assets/schema` are supported. Any other field returns an error.
  - `SEARCH_TYPE` (string, required, enum: EQ, NEQ, GT, LT, GTE, LTE, IN, NIN, RLIKE, NRLIKE, WILDCARD, WILDCARD_NOT, CONTAINS, NCONTAINS, IP_MATCH, NIP_MATCH, ARRAY_CONTAINS, ARRAY_NOT_CONTAINS, IS_EMPTY, NIS_EMPTY, REGEX, REGEX_NOT, IPLIST_MATCH, NLISTIP_MATCH, INCIDR, NINCIDR, INCIDR6, NINCIDR6, RANGE, RELATIVE_TIMESTAMP, JSON_IS_NOT_EMPTY, IS, IS_NOT, LIKE_ANY, NOT_LIKE_ANY, JSON_SEARCH, CONTAINS_IN_LIST, NOT_CONTAINS_IN_LIST, ARRAY_LEN_EQ, ARRAY_LEN_NEQ, ARRAY_CONTAINS_NUMBERS, JSON_EQ, JSON_NEQ, JSON_WILDCARD, JSON_WILDCARD_NOT, JSON_GT, JSON_LT, JSON_GTE, JSON_LTE, JSON_CONTAINS, JSON_CONTAINS_NOT, JSON_ARRAY_CONTAINS, JSON_ARRAY_CONTAINS_NOT, JSON_ARRAY_NOT_CONTAINED_IN, JSON_IS_EMPTY): The operator to apply to the `SEARCH_FIELD`. It defines how the `SEARCH_VALUE` is used to evaluate the `SEARCH_FIELD`. Operators are case-insensitive.
  - `SEARCH_VALUE` (required): The value that the `SEARCH_FIELD` is compared to, based on the `SEARCH_TYPE` operator. Can be a string, boolean, integer, or object. For example, to match a tag with `JSON_WILDCARD`, use `{"key": "owner", "value": "test"}`. `SEARCH_VALUE` is required in every condition, including for operators that ignore it, such as `IS_EMPTY` and `NIS_EMPTY`. For these operators, use any placeholder value, for example `"<No Value>"`. For ENUM fields, the value is case-insensitive and must be one of the values returned by `GET /public_api/v1/assets/enum/{field_name}`.
    - oneOf:
      - (string)
      - (boolean)
      - (integer)
      - (object)
    - (): The value that the `SEARCH_FIELD` is compared to, based on the `SEARCH_TYPE` operator. Can be a string, boolean, integer, or object. For example, to match a tag with `JSON_WILDCARD`, use `{"key": "owner", "value": "test"}`. `SEARCH_VALUE` is required in every condition, including for operators that ignore it, such as `IS_EMPTY` and `NIS_EMPTY`. For these operators, use any placeholder value, for example `"<No Value>"`. For ENUM fields, the value is case-insensitive and must be one of the values returned by `GET /public_api/v1/assets/enum/{field_name}`.
- `OrFilter` (object)
  - `OR` (array of , required): A list of filter conditions and nested `AND`/`OR` filter groups. Groups can be nested to any depth.
    - anyOf:
      - `FilterCondition`
      - `AndFilter`
      - `OrFilter`
- `update_group_id_body` (object)
  - `request_data` (object, required)
    - `asset_group` (`AssetGroup`, required)

## The GenericAssetGroupsResponse\_reply\_data object

Schemas:
- `GenericAssetGroupsResponse_reply_data` (object)
  - `success` (boolean)

## The GenericAssetGroupsResponse\_reply object

Schemas:
- `GenericAssetGroupsResponse_reply` (object)
  - `data` (`GenericAssetGroupsResponse_reply_data`)
- `GenericAssetGroupsResponse_reply_data` (object)
  - `success` (boolean)

## The CreateAssetGroupResponse\_reply\_data object

Schemas:
- `CreateAssetGroupResponse_reply_data` (object)
  - `asset_group_id` (integer): ID of the new Asset Group
  - `success` (boolean): Whether the Asset Group creation was successful

## The CreateAssetGroupResponse\_reply object

Schemas:
- `CreateAssetGroupResponse_reply` (object)
  - `data` (`CreateAssetGroupResponse_reply_data`)
- `CreateAssetGroupResponse_reply_data` (object)
  - `asset_group_id` (integer): ID of the new Asset Group
  - `success` (boolean): Whether the Asset Group creation was successful

## The GenericApiResponse\_reply\_metadata object

Schemas:
- `GenericApiResponse_reply_metadata` (object)
  - `filter_count` (integer)
  - `total_count` (integer)

## The GenericApiResponse\_reply object

Schemas:
- `GenericApiResponse_reply` (object)
  - `data` (array of object)
  - `metadata` (`GenericApiResponse_reply_metadata`)
- `GenericApiResponse_reply_metadata` (object)
  - `filter_count` (integer)
  - `total_count` (integer)

## The GetSchemaResponse\_reply object

Schemas:
- `GetSchemaResponse_reply` (object)
  - `data` (array of `SchemaField`)
- `SchemaField` (object)
  - `data_type` (string, enum: TEXT, ENUM, INT, JSON, BOOLEAN, TIMESTAMP, FLOAT): Data type
  - `field_name` (string): Data model field name
  - `field_pretty_name` (string): Data model pretty field name

## The EnumValuesResponse\_reply object

Schemas:
- `EnumField` (object)
  - `NAME` (string)
  - `PRETTY_NAME` (string)
- `EnumValuesResponse_reply` (object)
  - `data` (array of `EnumField`)

## The GetLegacyExceptionDataRequest object

[only XSIAM XDR]

Schemas:
- `GetLegacyExceptionDataRequest` (object): Request body containing pagination, sorting, and filtering parameters for fetching legacy exception rules.
  - Request body containing pagination, sorting, and filtering parameters for fetching legacy exception rules.
  - `request_data` (object, required): Request body containing pagination, sorting, and filtering parameters.
    - `filters` (array of object): List of filter conditions. Multiple filters are combined with AND logic.
      - `field` (string, required): The field name to filter on. For example, `id`, `rule_name`, `platform`, `status`, `created_by`, `user_email`, `module` and `profile_ids`.
      - `operator` (string, required): The comparison operator. Most fields support `eq` operator. The `module` and `profile_ids` fields support `in` operator.
      - `value` (required): The value to compare against. Type should match the field type. Can be a string or number depending on the operator. **Examples:** * If the `field` is `status`, the `value` can be `ENABLED` or `DISABLED` * If the `field` is `platform`, the `value` can be a string such as `Windows`, `macOS`, or `Linux`
        - oneOf:
          - (string)
          - (integer)
        - (): The value to compare against. Type should match the field type. Can be a string or number depending on the operator. **Examples:** * If the `field` is `status`, the `value` can be `ENABLED` or `DISABLED` * If the `field` is `platform`, the `value` can be a string such as `Windows`, `macOS`, or `Linux`
    - `search_from` (integer, minimum 0, default `0`): Starting index for pagination (zero-based). Defines the offset from which to begin returning results.
    - `search_to` (integer, minimum 1, default `100`): Ending index for pagination (exclusive). Defines the maximum number of results to return (search_to - search_from).
    - `sort` (object): Defines sorting criteria for query results.
      - `field` (string, required): Field name to sort by. For example, `id`, `rule_name`, `platform`, `modification_time`, `status`, and `user_email`.
      - `keyword` (string, required, enum: asc, desc): Determines the sort order.

[/only]

[only CLOUD]

Schemas:
- `GetLegacyExceptionDataRequest` (object)
  - `request_data` (object, required): Request body containing pagination, sorting, and filtering parameters.
    - `filters` (array of object): List of filter conditions. Multiple filters are combined with AND logic.
      - `field` (string, required): The field name to filter on. For example, `id`, `rule_name`, `platform`, `status`, `created_by`, and `user_email`.
      - `operator` (string, required): The comparison operator. Currently, **all** the fields only support `eq`condition.
      - `value` (string, required): The value to compare against. Type should match the field type. Can be a string or number depending on the operator. **Examples:** * If the `field` is `status`, the `value` can be `ENABLED` or `DISABLED` * If the `field` is `platform`, the `value` can be a string such as `Windows`, `macOS`, or `Linux`
    - `search_from` (integer, minimum 0, default `0`): Starting index for pagination (zero-based). Defines the offset from which to begin returning results.
    - `search_to` (integer, minimum 1, default `100`): Ending index for pagination (exclusive). Defines the maximum number of results to return (search_to - search_from).
    - `sort` (object): Defines sorting criteria for query results.
      - `field` (string, required): Field name to sort by.
      - `keyword` (string, required, enum: asc, desc): Determines the sort order.

[/only]

## The AddLegacyExceptionDataRequest object

[only XSIAM XDR]

Schemas:
- `AddLegacyExceptionDataRequest` (object): Request body for creating a legacy exception rule.
  - Request body for creating a legacy exception rule.
  - `conditions` (object, required): The conditions structure depends on the chosen `module`. Use [Get Legacy Exceptions Modules](https://app.gitbook.com/s/1ZrobAtcwfCDWAJAWeuj/cortex-platform/endpoint-management#post-public_api-v1-legacy_exceptions-get_modules) endpoint to get the `conditions_definition` for each module.
  - `description` (string): Optional description of the exception rule.
  - `module` (integer, required, minimum 1): Numeric ID of the protection module to create the exception for. Get valid module IDs from [Get Legacy Exceptions Modules](https://app.gitbook.com/s/1ZrobAtcwfCDWAJAWeuj/cortex-platform/endpoint-management#post-public_api-v1-legacy_exceptions-get_modules) endpoint.
  - `name` (string, required, minLength 1, maxLength 128): Name for the legacy exception rule.
  - `platform` (string, required): Target platform for the exception. Must be one of the platforms supported by the chosen module (see [Get Legacy Exceptions Modules](https://app.gitbook.com/s/1ZrobAtcwfCDWAJAWeuj/cortex-platform/endpoint-management#post-public_api-v1-legacy_exceptions-get_modules) endpoint response).
  - `profile_ids` (array of integer, required): List of prevention profile IDs this exception rule applies to. Use [Get Profiles](https://app.gitbook.com/s/1ZrobAtcwfCDWAJAWeuj/cortex-platform/endpoint-management#post-public_api-v1-endpoints-get_profiles) endpoint to find existing profile IDs. - For `scope: PROFILE`: provide one or more profile IDs (e.g. `[29]`) - For `scope: GLOBAL`: must be an empty array `[]`
  - `scope` (string, required): Scope of the exception: - `PROFILE` — exception applies to specific prevention profiles listed in `profile_ids` - `GLOBAL` — exception applies globally; `profile_ids` must be `[]` and the module must be an **Exception**-type module
  - `status` (string, required): Status of the rule. Allowed values: `ENABLED` or `DISABLED`.

[/only]

[only CLOUD]

Schemas:
- `AddLegacyExceptionDataRequest` (object): Request body for creating a legacy exception rule.
  - Request body for creating a legacy exception rule.
  - `conditions` (object, required): The conditions structure depends on the chosen `module`. Use [Get Legacy Exceptions Modules](https://app.gitbook.com/s/ZuJbX2x7VQJhNovscCwE/cortex-platform/endpoint-management#post-public_api-v1-legacy_exceptions-get_modules) endpoint to get the `conditions_definition` for each module.
  - `description` (string): Optional description of the exception rule.
  - `module` (integer, required, minimum 1): Numeric ID of the protection module to create the exception for. Get valid module IDs from [Get Legacy Exceptions Modules](https://app.gitbook.com/s/ZuJbX2x7VQJhNovscCwE/cortex-platform/endpoint-management#post-public_api-v1-legacy_exceptions-get_modules) endpoint.
  - `name` (string, required, minLength 1, maxLength 128): Name for the legacy exception rule.
  - `platform` (string, required): Target platform for the exception. Must be one of the platforms supported by the chosen module (see [Get Legacy Exceptions Modules](https://app.gitbook.com/s/ZuJbX2x7VQJhNovscCwE/cortex-platform/endpoint-management#post-public_api-v1-legacy_exceptions-get_modules) endpoint response).
  - `profile_ids` (array of integer, required): List of prevention profile IDs this exception rule applies to. Use [Get endpoint security profiles](https://app.gitbook.com/s/ZuJbX2x7VQJhNovscCwE/cortex-platform/endpoint-management#post-public_api-v1-endpoints-get_profiles) endpoint to find existing profile IDs. - For `scope: PROFILE`: provide one or more profile IDs (e.g. `[29]`) - For `scope: GLOBAL`: must be an empty array `[]`
  - `scope` (string, required): Scope of the exception: - `PROFILE` — exception applies to specific prevention profiles listed in `profile_ids` - `GLOBAL` — exception applies globally; `profile_ids` must be `[]` and the module must be an **Exception**-type module
  - `status` (string, required): Status of the rule. Allowed values: `ENABLED` or `DISABLED`.

[/only]

## The EditLegacyExceptionDataRequest object

[only XSIAM XDR]

Schemas:
- `EditLegacyExceptionDataRequest` (object): Request body for editing or updating an existing legacy exception rule.
  - Request body for editing or updating an existing legacy exception rule.
  - `exception_id` (string, required): The ID of the legacy exception to edit. Corresponds to the `id` field returned by the fetch API.
  - `update_data` (object, required)
    - `conditions` (object, required): The conditions structure depends on the chosen `module`. Use [Get Legacy Exceptions Modules](https://app.gitbook.com/s/1ZrobAtcwfCDWAJAWeuj/cortex-platform/endpoint-management#post-public_api-v1-legacy_exceptions-get_modules) endpoint to get the `conditions_definition` for each module.
    - `description` (string): Optional description of the exception rule.
    - `module` (integer, required): Numeric ID of the protection module to create the exception for. Get valid module IDs from [Get Legacy Exceptions Modules](https://app.gitbook.com/s/1ZrobAtcwfCDWAJAWeuj/cortex-platform/endpoint-management#post-public_api-v1-legacy_exceptions-get_modules) endpoint.
    - `name` (string, required): Name for the legacy exception rule.
    - `platform` (string, required): Target platform for the exception. Must be one of the platforms supported by the chosen module (see [Get Legacy Exceptions Modules](https://app.gitbook.com/s/1ZrobAtcwfCDWAJAWeuj/cortex-platform/endpoint-management#post-public_api-v1-legacy_exceptions-get_modules) endpoint response).
    - `profile_ids` (array of integer, required): List of prevention profile IDs this exception rule applies to. Use [Get Profiles](https://app.gitbook.com/s/1ZrobAtcwfCDWAJAWeuj/cortex-platform/endpoint-management#post-public_api-v1-endpoints-get_profiles) endpoint to find existing profile IDs. - For `scope: PROFILE`: provide one or more profile IDs (e.g. `[29]`) - For `scope: GLOBAL`: must be an empty array `[]`
    - `scope` (string, required): Scope of the exception: - `PROFILE` — exception applies to specific prevention profiles listed in `profile_ids` - `GLOBAL` — exception applies globally; `profile_ids` must be `[]` and the module must be an **Exception**-type module
    - `status` (string, required): Status of the rule. Allowed values: `ENABLED` or `DISABLED`.

[/only]

[only CLOUD]

Schemas:
- `EditLegacyExceptionDataRequest` (object): Request body for editing or updating an existing legacy exception rule.
  - Request body for editing or updating an existing legacy exception rule.
  - `exception_id` (string, required): The ID of the legacy exception to edit. Corresponds to the `id` field returned by the fetch API.
  - `update_data` (object, required)
    - `conditions` (object, required): The conditions structure depends on the chosen `module`. Use [Get Legacy Exceptions Modules](https://app.gitbook.com/s/ZuJbX2x7VQJhNovscCwE/cortex-platform/endpoint-management#post-public_api-v1-legacy_exceptions-get_modules) endpoint to get the `conditions_definition` for each module.
    - `description` (string): Optional description of the exception rule.
    - `module` (integer, required): Numeric ID of the protection module to create the exception for. Get valid module IDs from [Get Legacy Exceptions Modules](https://app.gitbook.com/s/ZuJbX2x7VQJhNovscCwE/cortex-platform/endpoint-management#post-public_api-v1-legacy_exceptions-get_modules) endpoint.
    - `name` (string, required): Name for the legacy exception rule.
    - `platform` (string, required): Target platform for the exception. Must be one of the platforms supported by the chosen module (see [Get Legacy Exceptions Modules](https://app.gitbook.com/s/ZuJbX2x7VQJhNovscCwE/cortex-platform/endpoint-management#post-public_api-v1-legacy_exceptions-get_modules) endpoint response).
    - `profile_ids` (array of integer, required): List of prevention profile IDs this exception rule applies to. Use [Get endpoint security profiles](https://app.gitbook.com/s/ZuJbX2x7VQJhNovscCwE/cortex-platform/endpoint-management#post-public_api-v1-endpoints-get_profiles) endpoint to find existing profile IDs. - For `scope: PROFILE`: provide one or more profile IDs (e.g. `[29]`) - For `scope: GLOBAL`: must be an empty array `[]`
    - `scope` (string, required): Scope of the exception: - `PROFILE` — exception applies to specific prevention profiles listed in `profile_ids` - `GLOBAL` — exception applies globally; `profile_ids` must be `[]` and the module must be an **Exception**-type module
    - `status` (string, required): Status of the rule. Allowed values: `ENABLED` or `DISABLED`.

[/only]

## The GetPublicLegacyExceptionResponse object

[only XSIAM XDR]

Schemas:
- `GetPublicLegacyExceptionResponse` (object) Get Legacy Exception Response.: A legacy exception record as returned by the fetch API.
  - A legacy exception record as returned by the fetch API.
  - `reply` (object)
    - `DATA` (array of object)
      - `associated_targets` (array of string): Describes the endpoint targeting scope of the exception.
      - `conditions` (string): Human-readable string representation of the exception conditions. This is a display string only.
      - `created_by` (string): Name of the user or API Key that created the legacy exception rule. **Note**: API-created exception rules show as "Public API - <key_id>".
      - `description` (string): Optional description of the exception rule.
      - `generating_alert_id` (): ID of the alert that generated this exception, if applicable.
      - `id` (string): Unique identifier of the legacy exception rule.
      - `is_in_user_scope` (boolean): Whether the exception is within the current user's RBAC scope.
      - `modification_time` (integer): Unix timestamp in milliseconds of the last modification.
      - `module` (integer): Numeric ID of the protection module this exception applies to.
      - `module_name` (string): Name of the protection module.
      - `platform` (string): Target platform for the exception rule.
      - `profile_ids` (array of integer): List of prevention profile IDs this exception is scoped to. Empty array `[]` indicates a GLOBAL scope exception.
      - `rule_name` (string): Name of the legacy exception rule.
      - `status` (string): Indicates the current status of the rule.
      - `user_email` (string): Email of the user who created the exception. **Note**: API-created exceptions show `n/a`.
    - `FILTER_COUNT` (integer): The number of rules returned in the current response after applying filters.
    - `TOTAL_COUNT` (integer): The total number of rules available that match the filter criteria, regardless of pagination.

[/only]

[only CLOUD]

Schemas:
- `GetPublicLegacyExceptionResponse` (object) Get Legacy Exception Response.: A legacy exception record as returned by the fetch API.
  - A legacy exception record as returned by the fetch API.
  - `reply` (object)
    - `DATA` (array of object)
      - `associated_targets` (array of string): Describes the endpoint targeting scope of the exception.
      - `conditions` (string): Human-readable string representation of the exception conditions. This is a display string only.
      - `created_by` (string): Name of the user or API Key that created the legacy exception rule. **Note**: API-created exception rules show as "Public API - <key_id>".
      - `description` (string): Optional description of the exception rule.
      - `generating_alert_id` (string): ID of the alert that generated this exception, if applicable.
      - `id` (string): Unique identifier of the legacy exception rule.
      - `is_in_user_scope` (boolean): Whether the exception is within the current user's RBAC scope.
      - `modification_time` (integer): Unix timestamp in milliseconds of the last modification.
      - `module` (integer): Numeric ID of the protection module this exception applies to.
      - `module_name` (string): Name of the protection module.
      - `platform` (string): Target platform for the exception rule.
      - `profile_ids` (array of integer): List of prevention profile IDs this exception is scoped to. Empty array `[]` indicates a GLOBAL scope exception.
      - `rule_name` (string): Name of the legacy exception rule.
      - `status` (string): Indicates the current status of the rule.
      - `user_email` (string): Email of the user who created the exception. **Note**: API-created exceptions show `n/a`.
    - `FILTER_COUNT` (integer): The number of rules returned in the current response after applying filters.
    - `TOTAL_COUNT` (integer): The total number of rules available that match the filter criteria, regardless of pagination.

[/only]

## The GetProfilesRequestData object

Schemas:
- `GetProfilesRequestData` (object): Parameters for the `get_profiles` call
  - Parameters for the `get_profiles` call
  - `profile_ids` (array of integer int64): Optional list of profile IDs to filter by. When omitted or `null`, all profiles of the requested type are returned. When provided, only profiles whose `id` is in this list are returned. Must be a JSON array; passing a non-array value yields HTTP 400.
  - `type` (string, required, enum: prevention, extension): The category of profiles to retrieve. - `prevention` – standard endpoint prevention profiles managed by `ProfilesService` (malware, exploit, restrictions, agent-settings, exceptions, etc.) - `extension` – device-control and host-firewall profiles managed by `DeviceControlProfilesService`

[only CLOUD]

## The EditPreventionPolicyRequest object

Schemas:
- `EditPreventionPolicyRequest` (object)
  - `request_data` (`EditPreventionPolicyRequestData`, required)
- `EditPreventionPolicyRequestData` (object)
  - `edit_requests` (array of `PreventionPolicyEditParameters`, required, minItems 1): List of policy rule edits to apply. All edits are validated before any change is persisted.
- `PolicyAndFilter` (object)
  - `AND` (array of `SearchCondition`, required, minItems 1): List of search condition objects (all must match).
- `PolicyOrFilter` (object)
  - `OR` (array of `PolicyAndFilter`, required, minItems 2): List of AND-groups (at least two). The rule matches if any group matches.
- `PreventionPolicyEditParameters` (object)
  - `agent_settings_id` (integer): ID of the **Agent Settings** profile to assign to this rule. The profile must exist, be of type `AGENT_SETTINGS`, and match the rule's OS platform.
  - `description` (string): New description for the rule. Must be a string (may be empty only if the field is omitted entirely; an explicit empty string is rejected). Cannot be set on the default rule.
  - `exceptions_id` (integer): ID of the **Exceptions** profile to assign to this rule. The profile must exist, be of type `EXCEPTIONS`, and match the rule's OS platform.
  - `exploit_id` (integer): ID of the **Exploit** profile to assign to this rule. The profile must exist, be of type `EXPLOIT`, and match the rule's OS platform.
  - `id` (string, required, minLength 32, maxLength 32, pattern `^[0-9a-fA-F]{32}$`): 32-character hexadecimal UUID of the prevention policy rule to edit. Must be an existing rule ID.
  - `malware_id` (integer): ID of the **Malware** profile to assign to this rule. The profile must exist, be of type `MALWARE`, and match the rule's OS platform.
  - `name` (string, minLength 1): New display name for the rule. Must be a non-empty string. Cannot be set on the default (catch-all) rule.
  - `restrictions_id` (integer): ID of the **Restrictions** profile to assign to this rule. The profile must exist, be of type `RESTRICTIONS`, and match the rule's OS platform.
  - `target_filter` (object): Replaces the rule's target filter. Must be a valid filter object (see `TargetFilter`). Cannot be set on the default rule. The locked portion of the existing filter is preserved automatically.
    - allOf:
      - `TargetFilter`
    - (object): Replaces the rule's target filter. Must be a valid filter object (see `TargetFilter`). Cannot be set on the default rule. The locked portion of the existing filter is preserved automatically.
- `SearchCondition` (object)
  - `field` (string, required): The endpoint attribute to filter on. Must be one of: `agent_type`, `group_id`, `hostname`, `os_description`, `tags`.
  - `operator` (string, required): Comparison operator. Valid operators depend on the field: - `agent_type`: `EQ`, `NEQ` - `group_id`: `AGENTS_GROUP_EQ`, `AGENTS_GROUP_NEQ` - `hostname`, `os_description`: string operators (e.g. `EQ`, `NEQ`, `CONTAINS`) - `tags`: string or list operators
  - `value` (required): The value to compare against. Type depends on the field: - `agent_type`: string (AgentType enum value) - `group_id`: string (group name) - `hostname`, `os_description`: string - `tags`: string or array of strings
    - oneOf:
      - (string)
      - (array of string)
    - (): The value to compare against. Type depends on the field: - `agent_type`: string (AgentType enum value) - `group_id`: string (group name) - `hostname`, `os_description`: string - `tags`: string or array of strings
- `TargetFilter` (object): Defines which endpoints the policy rule targets. The filter is a structured condition tree with a single root connector (`AND` or `OR`). See the [Target Filter Fields](https://app.gitbook.com/s/ZuJbX2x7VQJhNovscCwE/cortex-platform/cortex-cloud-platform-papi-tables#target-filter-fields) table for allowed filter fields.
  - Defines which endpoints the policy rule targets. The filter is a structured condition tree with a single root connector (`AND` or `OR`). See the [Target Filter Fields](https://app.gitbook.com/s/ZuJbX2x7VQJhNovscCwE/cortex-platform/cortex-cloud-platform-papi-tables#target-filter-fields) table for allowed filter fields.
  - `filterData` (object): Root of the condition tree. Must contain exactly one key: either `AND` or `OR`.
    - oneOf:
      - `PolicyAndFilter`
      - `PolicyOrFilter`
    - (object): Root of the condition tree. Must contain exactly one key: either `AND` or `OR`.

## The EditPreventionPolicyRequestData object

Schemas:
- `EditPreventionPolicyRequestData` (object)
  - `edit_requests` (array of `PreventionPolicyEditParameters`, required, minItems 1): List of policy rule edits to apply. All edits are validated before any change is persisted.
- `PolicyAndFilter` (object)
  - `AND` (array of `SearchCondition`, required, minItems 1): List of search condition objects (all must match).
- `PolicyOrFilter` (object)
  - `OR` (array of `PolicyAndFilter`, required, minItems 2): List of AND-groups (at least two). The rule matches if any group matches.
- `PreventionPolicyEditParameters` (object)
  - `agent_settings_id` (integer): ID of the **Agent Settings** profile to assign to this rule. The profile must exist, be of type `AGENT_SETTINGS`, and match the rule's OS platform.
  - `description` (string): New description for the rule. Must be a string (may be empty only if the field is omitted entirely; an explicit empty string is rejected). Cannot be set on the default rule.
  - `exceptions_id` (integer): ID of the **Exceptions** profile to assign to this rule. The profile must exist, be of type `EXCEPTIONS`, and match the rule's OS platform.
  - `exploit_id` (integer): ID of the **Exploit** profile to assign to this rule. The profile must exist, be of type `EXPLOIT`, and match the rule's OS platform.
  - `id` (string, required, minLength 32, maxLength 32, pattern `^[0-9a-fA-F]{32}$`): 32-character hexadecimal UUID of the prevention policy rule to edit. Must be an existing rule ID.
  - `malware_id` (integer): ID of the **Malware** profile to assign to this rule. The profile must exist, be of type `MALWARE`, and match the rule's OS platform.
  - `name` (string, minLength 1): New display name for the rule. Must be a non-empty string. Cannot be set on the default (catch-all) rule.
  - `restrictions_id` (integer): ID of the **Restrictions** profile to assign to this rule. The profile must exist, be of type `RESTRICTIONS`, and match the rule's OS platform.
  - `target_filter` (object): Replaces the rule's target filter. Must be a valid filter object (see `TargetFilter`). Cannot be set on the default rule. The locked portion of the existing filter is preserved automatically.
    - allOf:
      - `TargetFilter`
    - (object): Replaces the rule's target filter. Must be a valid filter object (see `TargetFilter`). Cannot be set on the default rule. The locked portion of the existing filter is preserved automatically.
- `SearchCondition` (object)
  - `field` (string, required): The endpoint attribute to filter on. Must be one of: `agent_type`, `group_id`, `hostname`, `os_description`, `tags`.
  - `operator` (string, required): Comparison operator. Valid operators depend on the field: - `agent_type`: `EQ`, `NEQ` - `group_id`: `AGENTS_GROUP_EQ`, `AGENTS_GROUP_NEQ` - `hostname`, `os_description`: string operators (e.g. `EQ`, `NEQ`, `CONTAINS`) - `tags`: string or list operators
  - `value` (required): The value to compare against. Type depends on the field: - `agent_type`: string (AgentType enum value) - `group_id`: string (group name) - `hostname`, `os_description`: string - `tags`: string or array of strings
    - oneOf:
      - (string)
      - (array of string)
    - (): The value to compare against. Type depends on the field: - `agent_type`: string (AgentType enum value) - `group_id`: string (group name) - `hostname`, `os_description`: string - `tags`: string or array of strings
- `TargetFilter` (object): Defines which endpoints the policy rule targets. The filter is a structured condition tree with a single root connector (`AND` or `OR`). See the [Target Filter Fields](https://app.gitbook.com/s/ZuJbX2x7VQJhNovscCwE/cortex-platform/cortex-cloud-platform-papi-tables#target-filter-fields) table for allowed filter fields.
  - Defines which endpoints the policy rule targets. The filter is a structured condition tree with a single root connector (`AND` or `OR`). See the [Target Filter Fields](https://app.gitbook.com/s/ZuJbX2x7VQJhNovscCwE/cortex-platform/cortex-cloud-platform-papi-tables#target-filter-fields) table for allowed filter fields.
  - `filterData` (object): Root of the condition tree. Must contain exactly one key: either `AND` or `OR`.
    - oneOf:
      - `PolicyAndFilter`
      - `PolicyOrFilter`
    - (object): Root of the condition tree. Must contain exactly one key: either `AND` or `OR`.

## The PreventionPolicyEditParameters object

Schemas:
- `PolicyAndFilter` (object)
  - `AND` (array of `SearchCondition`, required, minItems 1): List of search condition objects (all must match).
- `PolicyOrFilter` (object)
  - `OR` (array of `PolicyAndFilter`, required, minItems 2): List of AND-groups (at least two). The rule matches if any group matches.
- `PreventionPolicyEditParameters` (object)
  - `agent_settings_id` (integer): ID of the **Agent Settings** profile to assign to this rule. The profile must exist, be of type `AGENT_SETTINGS`, and match the rule's OS platform.
  - `description` (string): New description for the rule. Must be a string (may be empty only if the field is omitted entirely; an explicit empty string is rejected). Cannot be set on the default rule.
  - `exceptions_id` (integer): ID of the **Exceptions** profile to assign to this rule. The profile must exist, be of type `EXCEPTIONS`, and match the rule's OS platform.
  - `exploit_id` (integer): ID of the **Exploit** profile to assign to this rule. The profile must exist, be of type `EXPLOIT`, and match the rule's OS platform.
  - `id` (string, required, minLength 32, maxLength 32, pattern `^[0-9a-fA-F]{32}$`): 32-character hexadecimal UUID of the prevention policy rule to edit. Must be an existing rule ID.
  - `malware_id` (integer): ID of the **Malware** profile to assign to this rule. The profile must exist, be of type `MALWARE`, and match the rule's OS platform.
  - `name` (string, minLength 1): New display name for the rule. Must be a non-empty string. Cannot be set on the default (catch-all) rule.
  - `restrictions_id` (integer): ID of the **Restrictions** profile to assign to this rule. The profile must exist, be of type `RESTRICTIONS`, and match the rule's OS platform.
  - `target_filter` (object): Replaces the rule's target filter. Must be a valid filter object (see `TargetFilter`). Cannot be set on the default rule. The locked portion of the existing filter is preserved automatically.
    - allOf:
      - `TargetFilter`
    - (object): Replaces the rule's target filter. Must be a valid filter object (see `TargetFilter`). Cannot be set on the default rule. The locked portion of the existing filter is preserved automatically.
- `SearchCondition` (object)
  - `field` (string, required): The endpoint attribute to filter on. Must be one of: `agent_type`, `group_id`, `hostname`, `os_description`, `tags`.
  - `operator` (string, required): Comparison operator. Valid operators depend on the field: - `agent_type`: `EQ`, `NEQ` - `group_id`: `AGENTS_GROUP_EQ`, `AGENTS_GROUP_NEQ` - `hostname`, `os_description`: string operators (e.g. `EQ`, `NEQ`, `CONTAINS`) - `tags`: string or list operators
  - `value` (required): The value to compare against. Type depends on the field: - `agent_type`: string (AgentType enum value) - `group_id`: string (group name) - `hostname`, `os_description`: string - `tags`: string or array of strings
    - oneOf:
      - (string)
      - (array of string)
    - (): The value to compare against. Type depends on the field: - `agent_type`: string (AgentType enum value) - `group_id`: string (group name) - `hostname`, `os_description`: string - `tags`: string or array of strings
- `TargetFilter` (object): Defines which endpoints the policy rule targets. The filter is a structured condition tree with a single root connector (`AND` or `OR`). See the [Target Filter Fields](https://app.gitbook.com/s/ZuJbX2x7VQJhNovscCwE/cortex-platform/cortex-cloud-platform-papi-tables#target-filter-fields) table for allowed filter fields.
  - Defines which endpoints the policy rule targets. The filter is a structured condition tree with a single root connector (`AND` or `OR`). See the [Target Filter Fields](https://app.gitbook.com/s/ZuJbX2x7VQJhNovscCwE/cortex-platform/cortex-cloud-platform-papi-tables#target-filter-fields) table for allowed filter fields.
  - `filterData` (object): Root of the condition tree. Must contain exactly one key: either `AND` or `OR`.
    - oneOf:
      - `PolicyAndFilter`
      - `PolicyOrFilter`
    - (object): Root of the condition tree. Must contain exactly one key: either `AND` or `OR`.

## The TargetFilter object

Schemas:
- `PolicyAndFilter` (object)
  - `AND` (array of `SearchCondition`, required, minItems 1): List of search condition objects (all must match).
- `PolicyOrFilter` (object)
  - `OR` (array of `PolicyAndFilter`, required, minItems 2): List of AND-groups (at least two). The rule matches if any group matches.
- `SearchCondition` (object)
  - `field` (string, required): The endpoint attribute to filter on. Must be one of: `agent_type`, `group_id`, `hostname`, `os_description`, `tags`.
  - `operator` (string, required): Comparison operator. Valid operators depend on the field: - `agent_type`: `EQ`, `NEQ` - `group_id`: `AGENTS_GROUP_EQ`, `AGENTS_GROUP_NEQ` - `hostname`, `os_description`: string operators (e.g. `EQ`, `NEQ`, `CONTAINS`) - `tags`: string or list operators
  - `value` (required): The value to compare against. Type depends on the field: - `agent_type`: string (AgentType enum value) - `group_id`: string (group name) - `hostname`, `os_description`: string - `tags`: string or array of strings
    - oneOf:
      - (string)
      - (array of string)
    - (): The value to compare against. Type depends on the field: - `agent_type`: string (AgentType enum value) - `group_id`: string (group name) - `hostname`, `os_description`: string - `tags`: string or array of strings
- `TargetFilter` (object): Defines which endpoints the policy rule targets. The filter is a structured condition tree with a single root connector (`AND` or `OR`). See the [Target Filter Fields](https://app.gitbook.com/s/ZuJbX2x7VQJhNovscCwE/cortex-platform/cortex-cloud-platform-papi-tables#target-filter-fields) table for allowed filter fields.
  - Defines which endpoints the policy rule targets. The filter is a structured condition tree with a single root connector (`AND` or `OR`). See the [Target Filter Fields](https://app.gitbook.com/s/ZuJbX2x7VQJhNovscCwE/cortex-platform/cortex-cloud-platform-papi-tables#target-filter-fields) table for allowed filter fields.
  - `filterData` (object): Root of the condition tree. Must contain exactly one key: either `AND` or `OR`.
    - oneOf:
      - `PolicyAndFilter`
      - `PolicyOrFilter`
    - (object): Root of the condition tree. Must contain exactly one key: either `AND` or `OR`.

## The PolicyAndFilter object

Schemas:
- `PolicyAndFilter` (object)
  - `AND` (array of `SearchCondition`, required, minItems 1): List of search condition objects (all must match).
- `SearchCondition` (object)
  - `field` (string, required): The endpoint attribute to filter on. Must be one of: `agent_type`, `group_id`, `hostname`, `os_description`, `tags`.
  - `operator` (string, required): Comparison operator. Valid operators depend on the field: - `agent_type`: `EQ`, `NEQ` - `group_id`: `AGENTS_GROUP_EQ`, `AGENTS_GROUP_NEQ` - `hostname`, `os_description`: string operators (e.g. `EQ`, `NEQ`, `CONTAINS`) - `tags`: string or list operators
  - `value` (required): The value to compare against. Type depends on the field: - `agent_type`: string (AgentType enum value) - `group_id`: string (group name) - `hostname`, `os_description`: string - `tags`: string or array of strings
    - oneOf:
      - (string)
      - (array of string)
    - (): The value to compare against. Type depends on the field: - `agent_type`: string (AgentType enum value) - `group_id`: string (group name) - `hostname`, `os_description`: string - `tags`: string or array of strings

## The PolicyOrFilter object

Schemas:
- `PolicyAndFilter` (object)
  - `AND` (array of `SearchCondition`, required, minItems 1): List of search condition objects (all must match).
- `PolicyOrFilter` (object)
  - `OR` (array of `PolicyAndFilter`, required, minItems 2): List of AND-groups (at least two). The rule matches if any group matches.
- `SearchCondition` (object)
  - `field` (string, required): The endpoint attribute to filter on. Must be one of: `agent_type`, `group_id`, `hostname`, `os_description`, `tags`.
  - `operator` (string, required): Comparison operator. Valid operators depend on the field: - `agent_type`: `EQ`, `NEQ` - `group_id`: `AGENTS_GROUP_EQ`, `AGENTS_GROUP_NEQ` - `hostname`, `os_description`: string operators (e.g. `EQ`, `NEQ`, `CONTAINS`) - `tags`: string or list operators
  - `value` (required): The value to compare against. Type depends on the field: - `agent_type`: string (AgentType enum value) - `group_id`: string (group name) - `hostname`, `os_description`: string - `tags`: string or array of strings
    - oneOf:
      - (string)
      - (array of string)
    - (): The value to compare against. Type depends on the field: - `agent_type`: string (AgentType enum value) - `group_id`: string (group name) - `hostname`, `os_description`: string - `tags`: string or array of strings

## The SearchCondition object

Schemas:
- `SearchCondition` (object)
  - `field` (string, required): The endpoint attribute to filter on. Must be one of: `agent_type`, `group_id`, `hostname`, `os_description`, `tags`.
  - `operator` (string, required): Comparison operator. Valid operators depend on the field: - `agent_type`: `EQ`, `NEQ` - `group_id`: `AGENTS_GROUP_EQ`, `AGENTS_GROUP_NEQ` - `hostname`, `os_description`: string operators (e.g. `EQ`, `NEQ`, `CONTAINS`) - `tags`: string or list operators
  - `value` (required): The value to compare against. Type depends on the field: - `agent_type`: string (AgentType enum value) - `group_id`: string (group name) - `hostname`, `os_description`: string - `tags`: string or array of strings
    - oneOf:
      - (string)
      - (array of string)
    - (): The value to compare against. Type depends on the field: - `agent_type`: string (AgentType enum value) - `group_id`: string (group name) - `hostname`, `os_description`: string - `tags`: string or array of strings

## The SuccessResponse object

Schemas:
- `SuccessResponse` (object)
  - `reply` (boolean): Always `true` on success.

## The ErrorResponse object

Schemas:
- `ErrorResponse` (object)
  - `reply` (object)
    - `err_code` (integer): HTTP-aligned error code.
    - `err_extra` (): Additional context about the error (field names, IDs, invalid values, etc.). Shape varies by error type. Depending on the endpoint, this is a string or an object.
      - oneOf:
        - (string)
        - (object)
      - (): Additional context about the error (field names, IDs, invalid values, etc.). Shape varies by error type. Depending on the endpoint, this is a string or an object.
    - `err_msg` (string): Human-readable error message.

[/only]

## The GetProfilesResponse object

Schemas:
- `GetProfilesResponse` (object): Successful response envelope
  - Successful response envelope
  - `reply` (array of `ProfileObject`): List of matching profile objects.
- `ProfileObject` (object): A single endpoint security profile. **Note**: The fields `is_in_user_scope` and `at_risk` exist in the internal data model but are **always stripped** before the API response is returned and will never appear in the output.
  - A single endpoint security profile. **Note**: The fields `is_in_user_scope` and `at_risk` exist in the internal data model but are **always stripped** before the API response is returned and will never appear in the output.
  - `associated_targets` (array of string): Human-readable list of policy rule targets (endpoint groups, tags, and so on.) that reference this profile, rendered as UI-friendly strings. `null` when the profile is not referenced by any policy rule.
  - `created_by` (string): Internal identifier (email or system name) of the creator
  - `created_by_pretty` (string): Display name of the creator
  - `creation_time` (integer int64): Profile creation timestamp in Unix epoch milliseconds
  - `description` (string): Optional free-text description of the profile
  - `id` (integer int64): Internal numeric profile ID
  - `is_default` (boolean): Whether this is the system-managed default profile for its type and OS
  - `is_disabled` (boolean): Whether this profile is currently disabled
  - `is_global` (boolean): Whether this profile is a global (cross-tenant) profile
  - `modification_time` (integer int64): Last modification timestamp in Unix epoch milliseconds
  - `modified_by` (string): Internal identifier of the last modifier
  - `modified_by_pretty` (string): Display name of the last modifier
  - `modules` (object): JSON object containing the profile's security module configuration. The schema varies by `type` and `platform`. Common top-level keys are module names (for example, `malware`, `exploit`, `agent_settings`), each containing mode and sub-option settings.
  - `name` (string): Human-readable profile name.
  - `type` (string, enum: AGENT_OS_WINDOWS, AGENT_OS_MAC, AGENT_OS_LINUX, AGENT_OS_ANDROID, AGENT_OS_IOS, AGENT_OS_CAAS_LINUX, AGENT_OS_SERVERLESS): Target operating system
  - `usage_count` (integer int32): Number of policy rules that reference this profile
  - `uuid` (string): Globally unique profile identifier (UUID v4)

## The ProfileObject object

Schemas:
- `ProfileObject` (object): A single endpoint security profile. **Note**: The fields `is_in_user_scope` and `at_risk` exist in the internal data model but are **always stripped** before the API response is returned and will never appear in the output.
  - A single endpoint security profile. **Note**: The fields `is_in_user_scope` and `at_risk` exist in the internal data model but are **always stripped** before the API response is returned and will never appear in the output.
  - `associated_targets` (array of string): Human-readable list of policy rule targets (endpoint groups, tags, and so on.) that reference this profile, rendered as UI-friendly strings. `null` when the profile is not referenced by any policy rule.
  - `created_by` (string): Internal identifier (email or system name) of the creator
  - `created_by_pretty` (string): Display name of the creator
  - `creation_time` (integer int64): Profile creation timestamp in Unix epoch milliseconds
  - `description` (string): Optional free-text description of the profile
  - `id` (integer int64): Internal numeric profile ID
  - `is_default` (boolean): Whether this is the system-managed default profile for its type and OS
  - `is_disabled` (boolean): Whether this profile is currently disabled
  - `is_global` (boolean): Whether this profile is a global (cross-tenant) profile
  - `modification_time` (integer int64): Last modification timestamp in Unix epoch milliseconds
  - `modified_by` (string): Internal identifier of the last modifier
  - `modified_by_pretty` (string): Display name of the last modifier
  - `modules` (object): JSON object containing the profile's security module configuration. The schema varies by `type` and `platform`. Common top-level keys are module names (for example, `malware`, `exploit`, `agent_settings`), each containing mode and sub-option settings.
  - `name` (string): Human-readable profile name.
  - `type` (string, enum: AGENT_OS_WINDOWS, AGENT_OS_MAC, AGENT_OS_LINUX, AGENT_OS_ANDROID, AGENT_OS_IOS, AGENT_OS_CAAS_LINUX, AGENT_OS_SERVERLESS): Target operating system
  - `usage_count` (integer int32): Number of policy rules that reference this profile
  - `uuid` (string): Globally unique profile identifier (UUID v4)

## The ProfileType object

Schemas:
- `ProfileType` (string, enum: Exploit, Malware, Restrictions, Agent Settings): The profile type.
  - (string, enum: Exploit, Malware, Restrictions, Agent Settings): The profile type.

## The Platform object

Schemas:
- `Platform` (string, enum: windows, linux, macos, android, ios, caas): The operating system platform to which the profile applies.
  - (string, enum: windows, linux, macos, android, ios, caas): The operating system platform to which the profile applies.

## The AgentType object

Schemas:
- `AgentType` (string, enum: targeted, cloud_optimized, standard): Optional. When provided, returns only modules supported by that agent type. - `standard`: Returns the full-featured modules supported by the agent. - `targeted`: Returns the modules supported by the Targeted agent type - `cloud_optimized`: Returns the modules supported by the Cloud-optimized agent type (Linux only). Note: When `agent_type` is specified, the response includes only modules supported by the selected agent type. When omitted, the endpoint returns the `standard` module list, preserving the default behavior.
  - (string, enum: targeted, cloud_optimized, standard): Optional. When provided, returns only modules supported by that agent type. - `standard`: Returns the full-featured modules supported by the agent. - `targeted`: Returns the modules supported by the Targeted agent type - `cloud_optimized`: Returns the modules supported by the Cloud-optimized agent type (Linux only). Note: When `agent_type` is specified, the response includes only modules supported by the selected agent type. When omitted, the endpoint returns the `standard` module list, preserving the default behavior.

## The ModuleMap object

Schemas:
- `ModuleMap` (object): Module settings keyed by module ID. Each value must match that module's `schema` from `get_modules`.
  - (any key: object)
  - (object): Module settings keyed by module ID. Each value must match that module's `schema` from `get_modules`.

## The GetModulesRequest object

Schemas:
- `AgentType` (string, enum: targeted, cloud_optimized, standard): Optional. When provided, returns only modules supported by that agent type. - `standard`: Returns the full-featured modules supported by the agent. - `targeted`: Returns the modules supported by the Targeted agent type - `cloud_optimized`: Returns the modules supported by the Cloud-optimized agent type (Linux only). Note: When `agent_type` is specified, the response includes only modules supported by the selected agent type. When omitted, the endpoint returns the `standard` module list, preserving the default behavior.
  - (string, enum: targeted, cloud_optimized, standard): Optional. When provided, returns only modules supported by that agent type. - `standard`: Returns the full-featured modules supported by the agent. - `targeted`: Returns the modules supported by the Targeted agent type - `cloud_optimized`: Returns the modules supported by the Cloud-optimized agent type (Linux only). Note: When `agent_type` is specified, the response includes only modules supported by the selected agent type. When omitted, the endpoint returns the `standard` module list, preserving the default behavior.
- `GetModulesRequest` (object)
  - `agent_type` (`AgentType`)
  - `platform` (`Platform`, required)
  - `profile_type` (`ProfileType`, required)
- `Platform` (string, enum: windows, linux, macos, android, ios, caas): The operating system platform to which the profile applies.
  - (string, enum: windows, linux, macos, android, ios, caas): The operating system platform to which the profile applies.
- `ProfileType` (string, enum: Exploit, Malware, Restrictions, Agent Settings): The profile type.
  - (string, enum: Exploit, Malware, Restrictions, Agent Settings): The profile type.

## The PublicModule object

Schemas:
- `PublicModule` (object)
  - `agent_type` (string, enum: standard, targeted, cloud_optimized): The agent type this module entry belongs to. `standard` when no `agent_type` was sent in the request.
  - `id` (string): Module ID, used as the key in the module maps on add / edit.
  - `platform` (string): The platform this module is available on.
  - `pretty_name` (string): Human-readable display name for the module.
  - `profile_type` (string): The profile type this module belongs to.
  - `schema` (object): JSON schema that the module's settings must match. Defines properties, constraints, and requirements.

## The AddProfileRequest object

Schemas:
- `AddProfileRequest` (object)
  - `cloud_optimized_modules` (): Cloud-Optimized module settings. Must be complete when sent.
    - allOf:
      - `ModuleMap`
    - (): Cloud-Optimized module settings. Must be complete when sent.
  - `description` (string): Optional profile description.
  - `modules` (): Optional. Standard module settings. Must be complete when sent. If omitted, the tenant's default standard settings are used.
    - allOf:
      - `ModuleMap`
    - (): Optional. Standard module settings. Must be complete when sent. If omitted, the tenant's default standard settings are used.
  - `name` (string, required, minLength 1, maxLength 600): Profile name. Must be unique for the platform and profile type.
  - `platform` (`Platform`, required)
  - `profile_type` (`ProfileType`, required)
  - `targeted_modules` (): Targeted module settings. Must be complete when sent.
    - allOf:
      - `ModuleMap`
    - (): Targeted module settings. Must be complete when sent.
- `ModuleMap` (object): Module settings keyed by module ID. Each value must match that module's `schema` from `get_modules`.
  - (any key: object)
  - (object): Module settings keyed by module ID. Each value must match that module's `schema` from `get_modules`.
- `Platform` (string, enum: windows, linux, macos, android, ios, caas): The operating system platform to which the profile applies.
  - (string, enum: windows, linux, macos, android, ios, caas): The operating system platform to which the profile applies.
- `ProfileType` (string, enum: Exploit, Malware, Restrictions, Agent Settings): The profile type.
  - (string, enum: Exploit, Malware, Restrictions, Agent Settings): The profile type.

## The EditProfileRequest object

Schemas:
- `EditProfileRequest` (object)
  - `profile_id` (integer, required): The unique identifier of the profile to update.
  - `update_data` (object, required): At least one field must be provided.
    - `cloud_optimized_modules` (): Cloud-Optimized module settings. Must be complete when sent.
      - allOf:
        - `ModuleMap`
      - (): Cloud-Optimized module settings. Must be complete when sent.
    - `description` (string): Profile description.
    - `modules` (): Standard module settings. Must be complete when sent.
      - allOf:
        - `ModuleMap`
      - (): Standard module settings. Must be complete when sent.
    - `name` (string, minLength 1, maxLength 600): Profile name.
    - `targeted_modules` (): Targeted module settings. Must be complete when sent.
      - allOf:
        - `ModuleMap`
      - (): Targeted module settings. Must be complete when sent.
- `ModuleMap` (object): Module settings keyed by module ID. Each value must match that module's `schema` from `get_modules`.
  - (any key: object)
  - (object): Module settings keyed by module ID. Each value must match that module's `schema` from `get_modules`.

## The ErrorReply object

[only XSIAM XDR]

Schemas:
- `ErrorReply` (object)
  - `reply` (object)
    - `err_code` (integer): Error code
    - `err_extra` (string): The specific reason.
    - `err_msg` (string): Additional context or specific reason for the error.

[/only]

[only CLOUD]

Schemas:
- `ErrorReply` (object)
  - `reply` (object)
    - `err_code` (integer): The error code indicating the type of error encountered.
    - `err_extra` (string): Provides specific details about the error.
    - `err_msg` (string): Additional context or specific reason for the error.

[/only]

## The BadRequestErrorResponse object

Schemas:
- `BadRequestErrorResponse` (object)
  - `err_code` (integer)
  - `err_extra` (string)
  - `err_msg` (string)

## The ConflictErrorResponse object

Schemas:
- `ConflictErrorResponse` (object)
  - `err_code` (integer)
  - `err_extra` (string)
  - `err_msg` (string)

## The BaseResponse object

Schemas:
- `BaseResponse` (object): Response returned when a configuration update succeeds. A `200` status indicates success.
  - Response returned when a configuration update succeeds. A `200` status indicates success.
  - `reply` (object): Always `null` for configuration update operations.

## The ContentManagementResponse object

Schemas:
- `ContentManagementResponse` (object): Current content management configuration settings.
  - Current content management configuration settings.
  - `reply` (object)
    - `bandwidth_in_mbps` (integer): The current maximum bandwidth in Mbps allocated for content downloads.
    - `enable_bandwidth_control` (boolean): Indicates whether bandwidth control is currently enabled for agent network consumption during content updates and package downloads.
    - `enable_minor_content_version_updates` (boolean): Indicates whether automatic minor content updates between major content releases are enabled.

## The SetContentManagementRequest object

Schemas:
- `SetContentManagementRequest` (object): Request payload for updating agent content management settings.
  - Request payload for updating agent content management settings.
  - `request_data` (object)
    - `bandwidth_in_mbps` (integer, required, minimum 20, maximum 10000): Defines the maximum bandwidth allocated for agent content downloads in megabits per second (Mbps). Must be between 20 and 10000 Mbps.
    - `enable_bandwidth_control` (boolean, required): Enables bandwidth control for the agent network consumption during content updates and package downloads.
    - `enable_minor_content_version_updates` (boolean, required): Enables delivery of minor content updates between major content releases. When `true`, the agents receive more frequent content updates to improve their ability to protect against emerging threats. When `false`, agents receive updates only during major content releases.

## The AgentStatusResponse object

Schemas:
- `AgentStatusResponse` (object): Current agent status timeout configuration.
  - Current agent status timeout configuration.
  - `reply` (object)
    - `agent_deletion_retention` (integer): Indicates the number of days to retain agent data before deletion from the Cortex database after loss of connection.
    - `license_revocation_after_lost_connection` (integer): Indicates the current number of days after which the license is revoked when an agent loses connection to Cortex.

## The SetAgentStatusRequest object

Schemas:
- `SetAgentStatusRequest` (object): Request payload for updating agent status timeout configuration.
  - Request payload for updating agent status timeout configuration.
  - `request_data` (object)
    - `agent_deletion_retention` (integer, required, minimum 3, maximum 360, default `180`): Number of days to retain agent data before deletion from the Cortex database after loss of connection. Ensure that this value is greater than the `license_revocation_after_lost_connection` period. Day one is counted as the first 24 hours with no connection.
    - `license_revocation_after_lost_connection` (integer, required, minimum 2, maximum 60, default `30`): Number of days after which the license is revoked when an agent loses connection to Cortex. Day one is counted as the first 24 hours with no connection.

## The AgentAutoUpgradeResponse object

Schemas:
- `AgentAutoUpgradeResponse` (object): Current agent auto-upgrade configuration.
  - Current agent auto-upgrade configuration.
  - `reply` (object)
    - `amount_of_parallel_upgrades` (integer): The current maximum number of agents that can be upgraded simultaneously.

## The SetAgentAutoUpgradeRequest object

Schemas:
- `SetAgentAutoUpgradeRequest` (object): Request payload for updating agent auto-upgrade configuration.
  - Request payload for updating agent auto-upgrade configuration.
  - `request_data` (object)
    - `amount_of_parallel_upgrades` (integer, required, minimum 1, maximum 2000): Specify the desired maximum number of agents to upgrade simultaneously.

## The WildfireAnalysisResponse object

Schemas:
- `WildfireAnalysisResponse` (object): Current WildFire analysis configuration.
  - Current WildFire analysis configuration.
  - `reply` (object)
    - `enable_wildfire_analysis_scoring_for_benign_verdicts` (boolean): Indicates whether WildFire analysis scoring is currently applied to files that received a benign verdict.

## The SetWildfireAnalysisRequest object

Schemas:
- `SetWildfireAnalysisRequest` (object): Request payload for updating WildFire analysis configuration.
  - Request payload for updating WildFire analysis configuration.
  - `request_data` (object)
    - `enable_wildfire_analysis_scoring_for_benign_verdicts` (boolean, required): Set to `true` to enable WildFire analysis scoring for files that received a benign verdict.

## The InformativeBTPIssuesResponse object

Schemas:
- `InformativeBTPIssuesResponse` (object): Current informative BTP issues display configuration.
  - Current informative BTP issues display configuration.
  - `reply` (object)
    - `display_unique_and_informative_btp_rules` (boolean): Indicates whether unique and informative Behavioral Threat Protection (BTP) rules are currently displayed in the console.

## The SetInformativeBTPIssuesRequest object

Schemas:
- `SetInformativeBTPIssuesRequest` (object): Request payload for updating informative BTP issues display configuration.
  - Request payload for updating informative BTP issues display configuration.
  - `request_data` (object)
    - `display_unique_and_informative_btp_rules` (boolean, required): Set to `true` to display unique and informative Behavioral Threat Protection (BTP) rules in the console.

## The LogCollectionResponse object

Schemas:
- `LogCollectionResponse` (object): Current Cortex log collection configuration.
  - Current Cortex log collection configuration.
  - `reply` (object)
    - `allow_logs_collection` (boolean): Indicates whether agents are currently allowed to collect and send diagnostic logs.

## The SetLogCollectionRequest object

Schemas:
- `SetLogCollectionRequest` (object): Request payload for updating Cortex log collection configuration.
  - Request payload for updating Cortex log collection configuration.
  - `request_data` (object)
    - `allow_logs_collection` (boolean, required): Set to `true` to allow agents to collect and send diagnostic logs.

## The ActionCenterExpirationResponse object

Schemas:
- `ActionCenterExpirationResponse` (object): Current action center expiration settings. Keys represent action types and values represent the current expiration in days.
  - Current action center expiration settings. Keys represent action types and values represent the current expiration in days.
  - `reply` (object)
    - (any key: integer): The current expiration in days for the action type.

## The SetActionCenterExpirationRequest object

Schemas:
- `SetActionCenterExpirationRequest` (object): Request payload for updating action center expiration settings. Specify action types as keys and the expiration in days as values.
  - Request payload for updating action center expiration settings. Specify action types as keys and the expiration in days as values.
  - `request_data` (object, minProperties 1)
    - (any key: integer, minimum 1, maximum 30): The expiration in days for the action type. Must be between 1 and 30.

## The CriticalEnvironmentVersionsResponse object

Schemas:
- `CriticalEnvironmentVersionsResponse` (object): Current critical environment versions configuration.
  - Current critical environment versions configuration.
  - `reply` (object)
    - `enabled_critical_environment_versions` (boolean): Indicates whether version enforcement is currently enabled for agents in critical environments.

## The SetCriticalEnvironmentVersionsRequest object

Schemas:
- `SetCriticalEnvironmentVersionsRequest` (object): Request payload for updating critical environment versions configuration.
  - Request payload for updating critical environment versions configuration.
  - `request_data` (object)
    - `enabled_critical_environment_versions` (boolean, required): Set to `true` to enable version enforcement for agents in critical environments.

## The AdvancedAnalysisResponse object

Schemas:
- `AdvancedAnalysisResponse` (object): Current advanced analysis configuration.
  - Current advanced analysis configuration.
  - `reply` (object)
    - `automatically_apply_advanced_analysis_exceptions` (boolean): Indicates whether advanced analysis exceptions are currently applied automatically.
    - `automatically_upload_defined_issue_data_files` (boolean): Indicates whether defined issue data files are currently uploaded automatically for analysis.

## The SetAdvancedAnalysisRequest object

Schemas:
- `SetAdvancedAnalysisRequest` (object): Request payload for updating advanced analysis configuration.
  - Request payload for updating advanced analysis configuration.
  - `request_data` (object)
    - `automatically_apply_advanced_analysis_exceptions` (boolean, required): Set to `true` to automatically apply advanced analysis exceptions.
    - `automatically_upload_defined_issue_data_files` (boolean, required): Set to `true` to automatically upload defined issue data files for analysis.

## The EndpointAdministrationCleanupResponse object

Schemas:
- `EndpointAdministrationCleanupResponse` (object): Current endpoint administration cleanup configuration.
  - Current endpoint administration cleanup configuration.
  - `reply` (object)
    - `host_name` (boolean): Indicates whether hostname is currently used as a criterion for identifying duplicate endpoints. Null if cleanup has never been configured.
    - `ip` (boolean): Indicates whether IP address is currently used as a criterion for identifying duplicate endpoints. Null if cleanup has never been configured.
    - `mac` (boolean): Indicates whether MAC address is currently used as a criterion for identifying duplicate endpoints. Null if cleanup has never been configured.
    - `periodic_duplicate_cleanup` (boolean): Indicates whether periodic cleanup of duplicate endpoints is currently enabled.
    - `time_interval_hours` (integer, enum: 6, 12, 24, 168): The current time interval in hours between cleanup runs. Null if cleanup has never been configured. Valid values: `6` (every 6 hours), `12` (every 12 hours), `24` (daily), `168` (weekly).

## The SetEndpointAdministrationCleanupRequest object

Schemas:
- `SetEndpointAdministrationCleanupRequest` (object): Request payload for updating endpoint administration cleanup configuration. When `periodic_duplicate_cleanup` is `true`, at least one of `host_name`, `ip`, or `mac` must be `true`, and `time_interval_hours` is required.
  - Request payload for updating endpoint administration cleanup configuration. When `periodic_duplicate_cleanup` is `true`, at least one of `host_name`, `ip`, or `mac` must be `true`, and `time_interval_hours` is required.
  - `request_data` (object)
    - `host_name` (boolean): Set to `true` to use hostname as a criterion for identifying duplicate endpoints. Set to null to ignore this criterion.
    - `ip` (boolean): Set to `true` to use IP address as a criterion for identifying duplicate endpoints. Set to null to ignore this criterion.
    - `mac` (boolean): Set to `true` to use MAC address as a criterion for identifying duplicate endpoints. Set to null to ignore this criterion.
    - `periodic_duplicate_cleanup` (boolean, required): Set to `true` to enable periodic cleanup of duplicate endpoints.
    - `time_interval_hours` (integer, enum: 6, 12, 24, 168): Specify the time interval in hours between cleanup runs. Required when `periodic_duplicate_cleanup` is `true`. Valid values: `6` (every 6 hours), `12` (every 12 hours), `24` (daily), `168` (weekly).
