# Disable Injection and Prevention Rules Public API
Applies to: XSIAM XDR CLOUD
src: xsiam-api/disable-injection-and-prevention-rules/disable-injection-and-prevention-rules-public-api, xdr-api/disable-injection-and-prevention-rules/disable-injection-and-prevention-rules-public-api, cortex-cloud-api/disable-injection-and-prevention-rules/disable-injection-and-prevention-rules-public-api

## Get Disable Injection and Prevention rules

> Retrieves a paginated list of Disable Injection and Prevention rules based on optional filters and sorting criteria.\
> \
> This endpoint allows you to:\
> \- Retrieve all rules or filter by specific criteria\
> \- Sort results by any field in ascending or descending order\
> \- Paginate through large result sets\
> \- Get total count and filtered count of rules

Server: `https://api-yourfqdn`

**POST** `/public_api/v1/disable_injection_prevention_rules/fetch` (fetchDisableInjectionPreventionRules)
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Request body (application/json, required):
- `request_data` (`GetDataRequest`, required)
Responses:
- 200: Successful response
  - `PublicGetDataResponse`
- 400: Bad Request
  - `reply` (object)
    - `err_code` (integer): Numeric error code returned by the API.
    - `err_extra` (string): Detailed description of the error, including the cause and how to resolve it when applicable.
    - `err_msg` (string): Human-readable summary of the error.

Schemas:
- `GetDataRequest` (object): Request body containing pagination, sorting, and filtering parameters.
  - Request body containing pagination, sorting, and filtering parameters.
  - `filters` (array of `FilterRequest`)
  - `search_from` (integer, minimum 0, default `0`): Starting index for pagination (zero-based). Defines the offset from which to begin returning results.
  - `search_to` (integer, minimum 1, default `100`): Ending index for pagination (exclusive). Defines the maximum number of results to return (search_to - search_from).
  - `sort` (`SortingRequest`)
- `PublicGetDataResponse` (object)
  - `reply` (object): Container object for the response data and metadata
    - `data` (array of `DisableInjectionRulePAPIObject`)
    - `filter_count` (integer): The number of rules returned in the current response after applying filters.
    - `total_count` (integer): The total number of rules available that match the filter criteria, regardless of pagination.
- `DisableInjectionRulePAPIObject` (object): Array of Disable Injection and Prevention rule objects matching the query criteria.
  - Array of Disable Injection and Prevention rule objects matching the query criteria.
  - `created_by` (string): Name of the user or API key ID that created this rule.
  - `creation_time` (integer int64): Unix timestamp (milliseconds) when the rule was created.
  - `description` (string): Description of the rule's purpose and context.
  - `expiration_time` (integer int64): Unix timestamp (milliseconds) when the rule will expire.
  - `is_global` (boolean, default `false`): Indicates whether the rule applies globally to all endpoints or only to specific profiles. - `true`: Rule applies to all endpoints in the tenant. - `false`: Rule applies only to endpoints in the specified `profile_ids`.
  - `path` (string): Full file system path to the process executable.
  - `platform` (string): Target operating system to which the rule applies. For example: `windows`, `linux`, or `macos`.
  - `process_name` (string): Name of the process executable to which this rule applies. Should match the exact process name as it appears in the system.
  - `profile_ids` (array of integer): Array of profile IDs to which this rule applies. Only relevant when is_global is false. `null` or empty when `is_global` is `true`.
  - `rule_id` (string): Unique identifier for the rule. Auto-generated upon rule creation and used for all subsequent operations.
  - `rule_name` (string): Name of the rule.
  - `status` (string): Current status of the rule. For example: `active`, `disabled`, or `expired`. - `active`: Rule is active and being applied - `disabled`: Rule is inactive and not being applied - `expired`: Rule has passed its expiration time
- `FilterRequest` (object): Define filter condition for querying data.
  - Define filter condition for querying data.
  - `field` (string, required, minLength 1): The field name to filter on. For example, `rule_id`, `rule_name`, `status`,`platform`.
  - `operator` (string, required, minLength 1, default `eq`): Comparison operator to use for filtering. For example, (`eq` (equals), `neq` (not equals), `gte` (greater than or equal), `lte` (less than or equal), `contains` or `not_contains`)
  - `value` (string, required): The value to compare against. Type should match the field type. Can be a string or number depending on the operator. **Examples:** * If the `field` is `status`, the `value` can be `active`, `disabled`, or `expired` * If the `field` is `platform`, the `value` can be a string such as `windows`, `macos`, or `linux`
- `SortingRequest` (object): Defines sorting criteria for query results.
  - Defines sorting criteria for query results.
  - `field` (string, required, minLength 1): The field name to filter on. For example, `rule_id`, `rule_name`, `status`,`platform`.
  - `keyword` (string, required, enum: asc, desc): Determines the sort order.

## Add Disable Injection and Prevention rule

> Creates a new Disable Injection and Prevention rule to allow specific processes to bypass injection prevention.\
> \
> This endpoint allows you to:\
> \- Define a new rule with a unique name and description\
> \- Specify the target platform (Windows, Linux, or macOS)\
> \- Set the process name and path to be protected\
> \- Configure expiration time\
> \- Apply the rule globally or to specific profiles

Server: `https://api-yourfqdn`

**POST** `/public_api/v1/disable_injection_prevention_rules/add` (addDisableInjectionPreventionRule)
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Request body (application/json, required):
- `request_data` (`DisableInjectionAddRulePAPIRequest`, required)
Responses:
- 200: OK
  - `BaseResponseString`
- 400: Bad Request
  - `reply` (object)
    - `err_code` (integer): Numeric error code returned by the API.
    - `err_extra` (string): Detailed description of the error, including the cause and how to resolve it when applicable.
    - `err_msg` (string): Human-readable summary of the error.

Schemas:
- `DisableInjectionAddRulePAPIRequest` (object): Request schema for creating a new Disable Injection and Prevention rule. All required fields must be provided to successfully create a rule.
  - Request schema for creating a new Disable Injection and Prevention rule. All required fields must be provided to successfully create a rule.
  - `description` (string, required, maxLength 500): Description explaining the purpose and context of this rule. Maximum 500 characters.
  - `hours_to_expiration` (integer, required, enum: 24, 48): Number of hours until the rule expires. After expiration, the rule will no longer be applied. For example, 24 hours.
  - `path` (string, required, minLength 1, maxLength 1000): Full file system path to the process executable. Must be a valid path for the specified platform (1-1000 characters).
  - `platform` (string, required, enum: windows, linux, macos): Target operating system to which the rule applies.
  - `process_name` (string, required, minLength 1, maxLength 100): Name of the process executable to protect. Must match the exact process name (1-100 characters).
  - `profile_ids` (array of integer, items default `96`): Array of profile IDs to which this rule should apply. Required when `scope` is `profile`. Must be `null` or omitted when scope is `global`.
  - `rule_name` (string, required, minLength 1, maxLength 100): Unique name for the new rule. Must be between 1-100 characters and should be descriptive of the rule's purpose.
  - `scope` (string, required, enum: global, profile): Defines the application scope of the rule. - `global`: Rule applies to all endpoints all matching endpoints (by platform and agent version >= 7.9) - `profile`: Rule applies only to endpoints in the specified `profile_ids`
- `BaseResponseString` (object)
  - `reply` (string): Returns the Disable Injection and Prevention Rule ID.

## Disable Disable Injection and Prevention Rules

> Disables one or more existing Disable Injection and Prevention rules by their IDs.\
> \
> This endpoint allows you to:\
> \- Disable multiple rules in a single request\
> \- Immediately stop rules from being applied

Server: `https://api-yourfqdn`

**POST** `/public_api/v1/disable_injection_prevention_rules/disable` (disableDisableInjectionPreventionRules)
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Request body (application/json, required):
- `request_data` (`DisableInjectionDisableRulesPAPIRequest`, required)
Responses:
- 200: OK
  - `DisableInjectionResponseString`
- 404: Not Found
  - `reply` (object)
    - `err_code` (integer): Numeric error code returned by the API.
    - `err_extra` (string): Detailed description of the error, including the cause and how to resolve it when applicable.
    - `err_msg` (string): Human-readable summary of the error.

Schemas:
- `DisableInjectionDisableRulesPAPIRequest` (object): Request schema for disabling one or more existing Disable Injection Prevention rules. Requires at least one valid rule ID.
  - Request schema for disabling one or more existing Disable Injection Prevention rules. Requires at least one valid rule ID.
  - `rule_ids` (array of string, required, minLength 1): Array of rule IDs to disable. Must contain at least one valid rule ID.
- `DisableInjectionResponseString` (object)
  - `reply` (string): Describes the success message.
