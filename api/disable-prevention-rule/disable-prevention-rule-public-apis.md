# Disable Prevention Rule Public APIs
Applies to: XSIAM XDR CLOUD
src: xsiam-api/disable-prevention-rule/disable-prevention-rule-public-apis, xdr-api/disable-prevention-rule/disable-prevention-rule-public-apis, cortex-cloud-api/disable-prevention-rule/disable-prevention-rule-public-apis

## Get Disable Prevention Rules

[only XSIAM]

> Returns a list of Disable Prevention rules based on filters, sorting, and pagination.\
> \
> \*\*Required role:\*\* Any role with the \*\*Agent Profiles\*\* set to \*\*View\*\* (\`profiles\_view\`) or \*\*Global Exceptions\*\* set to \*\*View\*\* (\`global\_exceptions\_view\`) permission.\
> \
> \*\*Required licenses:\*\* Cortex XSIAM Enterprise, Cortex XSIAM Enterprise Plus, or Cortex XSIAM Premium. Not available with the Cortex XSIAM NG (SIEM-only) license alone (requires an endpoint or cloud agent add-on).

[/only]

[only XDR]

> Returns a list of Disable Prevention rules based on filters, sorting, and pagination.\
> \
> \*\*Required role:\*\* Any role with the \*\*Agent Profiles\*\* set to \*\*View\*\* (\`profiles\_view\`) or \*\*Global Exceptions\*\* set to \*\*View\*\* (\`global\_exceptions\_view\`) permission.\
> \
> \*\*Required licenses:\*\* Cortex XDR Prevent or Cortex XDR Pro per Endpoint. Not available with an XDR Pro per GB license alone.

[/only]

[only CLOUD]

> Returns a list of Disable Prevention rules based on filters, sorting, and pagination.\
> \
> \*\*Required role:\*\* Any role with the \*\*Agent Profiles\*\* set to \*\*View\*\* (\`profiles\_view\`) or \*\*Global Exceptions\*\* set to \*\*View\*\* (\`global\_exceptions\_view\`) permission.\
> \
> \*\*Required licenses:\*\* Cortex Cloud Runtime Security. In Cortex Cloud Posture Security, you need the Cortex Cloud Runtime Security add-on.

[/only]

Server: `https://api-yourfqdn`

**POST** `/public_api/v1/disable_prevention/fetch` (fetchDisablePreventionRules)
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Request body (application/json, required):
- `request_data` (`GetDataRequest`, required)
Responses:
- 200: OK
  - `PublicGetDataResponse`

Schemas:
- `GetDataRequest` (object)
  - `filters` (array of `FilterRequest`)
  - `search_from` (integer, minimum 0, default `0`): Zero-based index of the first Disable Prevention rule to return. Used for pagination.
  - `search_to` (integer, minimum 1, default `100`): Index number of Disable Prevention rules to return starting from `search_from`.
  - `sort` (`SortingRequest`)
- `PublicGetDataResponse` (object)
  - `reply` (object)
    - `data` (array of `DisablePreventionRulePAPIObject`)
    - `filter_count` (integer): The number of rules returned in the current response after applying filters.
    - `total_count` (integer): The total number of rules available that match the filter criteria, regardless of pagination.
- `DisablePreventionRulePAPIObject` (object)
  - `associated_targets` (array of string)
  - `conditions` (object): A combination of parameters configured during rule creation.
    - `command` (string): Command line argument
    - `hash` (string): SHA256 hash
    - `path` (string): Path to the required files or folders
    - `sign_thumbprint` (string): Certificate thumbprint
    - `signer` (string): Trusted signer
  - `created_by` (string): Name of the user who created the rule.
  - `description` (string): Description explaining the purpose and behavior of the rule.
  - `modification_time` (integer int64): Timestamp when the rule was last modified.
  - `module_ids` (array of integer): A list of module ids associated with the rule.
  - `platform` (string): Indicates the operating system to which the rule applies. For example, `windows`, `linux`, or `macos`
  - `profile_ids` (array of integer): A list of profile ids to which the rule is applied.
  - `rule_id` (string): The unique identifier of the Disable Prevention rule.
  - `rule_name` (string): Name of the Disable Prevention rule.
  - `scope` (string): Specifies the scope of the rule, such as `global` (All endpoints) or `profile` (Exception profiles).
  - `status` (string): Current state of the rule (for example, `enabled` or `disabled`).
  - `suppress_issue` (`SuppressIssue`)
  - `user_email` (string): Email address of the user associated with the creation or last modification of the rule.
- `FilterRequest` (object)
  - `field` (string, required): Rule attribute to apply the filter on. For example: `rule_id`, `status`, `modification_time`, `platform`).
  - `operator` (string, required, default `eq`): Comparison operator used for filtering. For example, (`eq`, `neq`, `gte`, `lte`, `contains` or `not_contains`)
  - `value` (object, required): The value to compare against the specified field. The expected data type and format depend on the field being filtered and the operator used. **Examples:** * If the `field` is `status`, the `value` can be `enabled` or `disabled`. * If the `field` is `modification_time`, the `value` should be a Unix timestamp in milliseconds (for example, **`1762870187000`**). * If the `field` is `platform`, the `value` can be a string such as `windows`, `macos`, or `linux`
- `SortingRequest` (object)
  - `field` (string, required): Rule attribute to apply the filter on. For example: `rule_id`, `status`, `modification_time`, `platform`).
  - `keyword` (string, required, enum: asc, desc): Determines the sort order.
- `SuppressIssue` (boolean, default `false`): Whether to suppress issue generation for activity that matches the disable prevention rule. - When `true`, prevention is disabled for the matched activity, and no issue, alert, or endpoint notification is generated. Requires Cortex XDR agent 9.4 or later. - When `false` (default), prevention remains enabled, and issues, alerts, and endpoint notifications are generated according to the applicable detection behavior.
  - (boolean, default `false`): Whether to suppress issue generation for activity that matches the disable prevention rule. - When `true`, prevention is disabled for the matched activity, and no issue, alert, or endpoint notification is generated. Requires Cortex XDR agent 9.4 or later. - When `false` (default), prevention remains enabled, and issues, alerts, and endpoint notifications are generated according to the applicable detection behavior.

## Get Disable Prevention Modules

[only XSIAM]

> Returns a list of available modules for a specific platform.\
> \
> \*\*Required role:\*\* Any role with the \*\*Agent Profiles\*\* set to \*\*View\*\* (\`profiles\_view\`) or \*\*Global Exceptions\*\* set to \*\*View\*\* (\`global\_exceptions\_view\`) permission.\
> \
> \*\*Required licenses:\*\* Cortex XSIAM Enterprise, Cortex XSIAM Enterprise Plus, or Cortex XSIAM Premium. Not available with the Cortex XSIAM NG (SIEM-only) license alone (requires an endpoint or cloud agent add-on).

[/only]

[only XDR]

> Returns a list of available modules for a specific platform.\
> \
> \*\*Required role:\*\* Any role with the \*\*Agent Profiles\*\* set to \*\*View\*\* (\`profiles\_view\`) or \*\*Global Exceptions\*\* set to \*\*View\*\* (\`global\_exceptions\_view\`) permission.\
> \
> \*\*Required licenses:\*\* Cortex XDR Prevent or Cortex XDR Pro per Endpoint. Not available with an XDR Pro per GB license alone.

[/only]

[only CLOUD]

> Returns a list of available modules for a specific platform.\
> \
> \*\*Required role:\*\* Any role with the \*\*Agent Profiles\*\* set to \*\*View\*\* (\`profiles\_view\`) or \*\*Global Exceptions\*\* set to \*\*View\*\* (\`global\_exceptions\_view\`) permission.\
> \
> \*\*Required licenses:\*\* Cortex Cloud Runtime Security. In Cortex Cloud Posture Security, you need the Cortex Cloud Runtime Security add-on.

[/only]

Server: `https://api-yourfqdn`

**POST** `/public_api/v1/disable_prevention/get_modules` (getDisablePreventionModules)
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Request body (application/json, required):
- `request_data` (`DisablePreventionGetModulesPAPIRequest`, required)
Responses:
- 200: OK
  - `BaseResponseArrayModules`

Schemas:
- `DisablePreventionGetModulesPAPIRequest` (object)
  - `platform` (string, required): Indicates the operating system to which the rule applies. For example, `windows`, `linux`, or `macos`.
- `BaseResponseArrayModules` (object)
  - `reply` (array of `DisablePreventionModulePAPIObject`)
- `DisablePreventionModulePAPIObject` (object)
  - `additionalProperties` (boolean)
  - `conditions_definition` (object): A combination of parameters configured during rule creation.
    - `properties` (object)
      - `command` (object): Command line argument
        - `description` (string)
        - `minLength` (integer)
        - `type` (string)
      - `hash` (object): SHA256 hash
        - `description` (string)
        - `type` (string)
      - `path` (object): Path to the required files or folders
        - `description` (string)
        - `minLength` (integer)
        - `type` (string)
      - `sign_thumbprint` (object): Certificate thumbprint
        - `description` (string)
        - `minLength` (integer)
        - `type` (string)
      - `signer` (object): Trusted signer
        - `description` (string)
        - `minLength` (integer)
        - `type` (string)
  - `description` (string): Description of the disable prevention rule.
  - `minProperties` (integer)
  - `module_id` (integer): Module ID associated with the rule.
  - `name` (string): Name of the security module.
  - `profile_type` (string): Type of security profile.

## Add Disable Prevention Rule

[only XSIAM]

> Creates a new Disable Prevention rule and returns its unique rule ID.\
> \
> \*\*Required role:\*\* Any role with the \*\*Agent Profiles\*\* set to \*\*View/Edit\*\* (\`profiles\_action\`) or \*\*Global Exceptions\*\* set to \*\*View/Edit\*\* (\`global\_exceptions\_action\`).\
> \
> \*\*Required licenses:\*\* Cortex XSIAM Enterprise, Cortex XSIAM Enterprise Plus, or Cortex XSIAM Premium. Not available with the Cortex XSIAM NG (SIEM-only) license alone (requires an endpoint or cloud agent add-on).

[/only]

[only XDR]

> Creates a new Disable Prevention rule and returns its unique rule ID.\
> \
> \*\*Required role:\*\* Any role with the \*\*Agent Profiles\*\* set to \*\*View/Edit\*\* (\`profiles\_action\`) or \*\*Global Exceptions\*\* set to \*\*View/Edit\*\* (\`global\_exceptions\_action\`).\
> \
> \*\*Required licenses:\*\* Cortex XDR Prevent or Cortex XDR Pro per Endpoint. Not available with an XDR Pro per GB license alone.

[/only]

[only CLOUD]

> Creates a new Disable Prevention rule and returns its unique rule ID.\
> \
> \*\*Required role:\*\* Any role with the \*\*Agent Profiles\*\* set to \*\*View/Edit\*\* (\`profiles\_action\`) or \*\*Global Exceptions\*\* set to \*\*View/Edit\*\* (\`global\_exceptions\_action\`).\
> \
> \*\*Required licenses:\*\* Cortex Cloud Runtime Security. In Cortex Cloud Posture Security, you need the Cortex Cloud Runtime Security add-on.

[/only]

Server: `https://api-yourfqdn`

**POST** `/public_api/v1/disable_prevention/add` (addDisablePreventionRule)
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Request body (application/json, required):
- `request_data` (`DisablePreventionAddRulePAPIRequest`, required)
Responses:
- 200: OK - returns the new rule ID
  - `BaseResponseString`

Schemas:
- `DisablePreventionAddRulePAPIRequest` ()
  - `DisablePreventionModifyRulePAPIRequestBase`
- `BaseResponseString` (object)
  - `reply` (string): Returns the Disable Prevention Rule ID.
- `DisablePreventionModifyRulePAPIRequestBase` (object)
  - `conditions` (object, required): A combination of parameters configured during rule creation.
    - `command` (string): Command line argument
    - `hash` (string): SHA256 hash
    - `path` (string): Path to the required files or folders
    - `sign_thumbprint` (string): Certificate thumbprint
    - `signer` (string): Trusted signer
  - `description` (string, minLength 1, maxLength 1000): Description explaining the purpose and behavior of the rule.
  - `module_ids` (array of integer, required, minLength 1): A list of module ids associated with the rule.
  - `platform` (string, required): Indicates the operating system to which the rule applies. For example, `windows`, `linux`, or `macos`
  - `profile_ids` (array of integer): A list of profile ids to which the rule is applied.
  - `rule_name` (string, required, minLength 1, maxLength 700): Name of the disable prevention rule.
  - `scope` (string, required): Specifies the scope of the rule, such as `global` (All endpoints) or `profile` (Exception profiles).
  - `status` (string, required): Status of the rule (for example, `enabled` or `disabled`).
  - `suppress_issue` (`SuppressIssue`)
- `SuppressIssue` (boolean, default `false`): Whether to suppress issue generation for activity that matches the disable prevention rule. - When `true`, prevention is disabled for the matched activity, and no issue, alert, or endpoint notification is generated. Requires Cortex XDR agent 9.4 or later. - When `false` (default), prevention remains enabled, and issues, alerts, and endpoint notifications are generated according to the applicable detection behavior.
  - (boolean, default `false`): Whether to suppress issue generation for activity that matches the disable prevention rule. - When `true`, prevention is disabled for the matched activity, and no issue, alert, or endpoint notification is generated. Requires Cortex XDR agent 9.4 or later. - When `false` (default), prevention remains enabled, and issues, alerts, and endpoint notifications are generated according to the applicable detection behavior.

## Edit Disable Prevention Rule

[only XSIAM]

> Updates an existing Disable Prevention rule. This request replaces the entire rule. Any optional field you leave out, including \`suppress\_issue\` and \`description\`, is reset to its default. To keep issue suppression enabled, include \`"suppress\_issue": true\` in every edit request.\
> \
> \*\*Required role:\*\* Any role with the \*\*Agent Profiles\*\* set to \*\*View/Edit\*\* (\`profiles\_action\`) or \*\*Global Exceptions\*\* set to \*\*View/Edit\*\* (\`global\_exceptions\_action\`).\
> \
> \*\*Required licenses:\*\* Cortex XSIAM Enterprise, Cortex XSIAM Enterprise Plus, or Cortex XSIAM Premium. Not available with the Cortex XSIAM NG (SIEM-only) license alone (requires an endpoint or cloud agent add-on).

[/only]

[only XDR]

> Updates an existing Disable Prevention rule. This request replaces the entire rule. Any optional field you leave out, including \`suppress\_issue\` and \`description\`, is reset to its default. To keep issue suppression enabled, include \`"suppress\_issue": true\` in every edit request.\
> \
> \*\*Required role:\*\* Any role with the \*\*Agent Profiles\*\* set to \*\*View/Edit\*\* (\`profiles\_action\`) or \*\*Global Exceptions\*\* set to \*\*View/Edit\*\* (\`global\_exceptions\_action\`).\
> \
> \*\*Required licenses:\*\* Cortex XDR Prevent or Cortex XDR Pro per Endpoint. Not available with an XDR Pro per GB license alone.

[/only]

[only CLOUD]

> Updates an existing Disable Prevention rule. This request replaces the entire rule. Any optional field you leave out, including \`suppress\_issue\` and \`description\`, is reset to its default. To keep issue suppression enabled, include \`"suppress\_issue": true\` in every edit request.\
> \
> \*\*Required role:\*\* Any role with the \*\*Agent Profiles\*\* set to \*\*View/Edit\*\* (\`profiles\_action\`) or \*\*Global Exceptions\*\* set to \*\*View/Edit\*\* (\`global\_exceptions\_action\`).\
> \
> \*\*Required licenses:\*\* Cortex Cloud Runtime Security. In Cortex Cloud Posture Security, you need the Cortex Cloud Runtime Security add-on.

[/only]

Server: `https://api-yourfqdn`

**POST** `/public_api/v1/disable_prevention/edit` (editDisablePreventionRule)
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Request body (application/json, required):
- `request_data` (`DisablePreventionEditRulePAPIRequest`, required)
Responses:
- 200: OK
  - `BaseResponseString`

Schemas:
- `DisablePreventionEditRulePAPIRequest` ()
  - allOf:
    - `DisablePreventionModifyRulePAPIRequestBase`
    - `rule_id` (string, required): The unique identifier of the Disable Prevention rule.
- `BaseResponseString` (object)
  - `reply` (string): Returns the Disable Prevention Rule ID.
- `DisablePreventionModifyRulePAPIRequestBase` (object)
  - `conditions` (object, required): A combination of parameters configured during rule creation.
    - `command` (string): Command line argument
    - `hash` (string): SHA256 hash
    - `path` (string): Path to the required files or folders
    - `sign_thumbprint` (string): Certificate thumbprint
    - `signer` (string): Trusted signer
  - `description` (string, minLength 1, maxLength 1000): Description explaining the purpose and behavior of the rule.
  - `module_ids` (array of integer, required, minLength 1): A list of module ids associated with the rule.
  - `platform` (string, required): Indicates the operating system to which the rule applies. For example, `windows`, `linux`, or `macos`
  - `profile_ids` (array of integer): A list of profile ids to which the rule is applied.
  - `rule_name` (string, required, minLength 1, maxLength 700): Name of the disable prevention rule.
  - `scope` (string, required): Specifies the scope of the rule, such as `global` (All endpoints) or `profile` (Exception profiles).
  - `status` (string, required): Status of the rule (for example, `enabled` or `disabled`).
  - `suppress_issue` (`SuppressIssue`)
- `SuppressIssue` (boolean, default `false`): Whether to suppress issue generation for activity that matches the disable prevention rule. - When `true`, prevention is disabled for the matched activity, and no issue, alert, or endpoint notification is generated. Requires Cortex XDR agent 9.4 or later. - When `false` (default), prevention remains enabled, and issues, alerts, and endpoint notifications are generated according to the applicable detection behavior.
  - (boolean, default `false`): Whether to suppress issue generation for activity that matches the disable prevention rule. - When `true`, prevention is disabled for the matched activity, and no issue, alert, or endpoint notification is generated. Requires Cortex XDR agent 9.4 or later. - When `false` (default), prevention remains enabled, and issues, alerts, and endpoint notifications are generated according to the applicable detection behavior.

## Delete Disable Prevention Rules

[only XSIAM]

> Deletes one or more Disable Prevention rules based on the provided rule ID.\
> \
> \*\*Required role:\*\* Any role with the \*\*Agent Profiles\*\* set to \*\*View/Edit\*\* (\`profiles\_action\`) or \*\*Global Exceptions\*\* set to \*\*View/Edit\*\* (\`global\_exceptions\_action\`).\
> \
> \*\*Required licenses:\*\* Cortex XSIAM Enterprise, Cortex XSIAM Enterprise Plus, or Cortex XSIAM Premium. Not available with the Cortex XSIAM NG (SIEM-only) license alone (requires an endpoint or cloud agent add-on).

[/only]

[only XDR]

> Deletes one or more Disable Prevention rules based on the provided rule ID.\
> \
> \*\*Required role:\*\* Any role with the \*\*Agent Profiles\*\* set to \*\*View/Edit\*\* (\`profiles\_action\`) or \*\*Global Exceptions\*\* set to \*\*View/Edit\*\* (\`global\_exceptions\_action\`).\
> \
> \*\*Required licenses:\*\* Cortex XDR Prevent or Cortex XDR Pro per Endpoint. Not available with an XDR Pro per GB license alone.

[/only]

[only CLOUD]

> Deletes one or more Disable Prevention rules based on the provided rule ID.\
> \
> \*\*Required role:\*\* Any role with the \*\*Agent Profiles\*\* set to \*\*View/Edit\*\* (\`profiles\_action\`) or \*\*Global Exceptions\*\* set to \*\*View/Edit\*\* (\`global\_exceptions\_action\`).\
> \
> \*\*Required licenses:\*\* Cortex Cloud Runtime Security. In Cortex Cloud Posture Security, you need the Cortex Cloud Runtime Security add-on.

[/only]

Server: `https://api-yourfqdn`

**POST** `/public_api/v1/disable_prevention/delete` (deleteDisablePreventionRules)
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Request body (application/json, required):
- `request_data` (`DisablePreventionDeleteRulesPAPIRequest`, required)
Responses:
- 200: OK
  - `DeleteResponseString`

Schemas:
- `DisablePreventionDeleteRulesPAPIRequest` (object)
  - `rule_ids` (array of string, required, minLength 1): The unique identifier of the Disable Prevention rule.
- `DeleteResponseString` (object)
  - `reply` (string): Describes the result of the API operation.
