# Models
Applies to: XSIAM XDR
src: xsiam-api/yara-rules-and-scans/models, xdr-api/yara-rules-and-scans/models

## The ErrorResponse object

Schemas:
- `ErrorResponse` (object): Standard error response returned when a request fails.
  - Standard error response returned when a request fails.
  - `reply` (object): Error details container.
    - `err_code` (integer): Numeric error code identifying the type of error.
    - `err_extra` (string): Additional context about the error, if available.
    - `err_msg` (string): Human-readable error message describing what went wrong.

## The YaraInsertRulesRequest object

Schemas:
- `YaraInsertRulesRequest` (object): Request to add YARA custom detection rules.
  - Request to add YARA custom detection rules.
  - `request_data` (object, required): The request payload envelope.
    - `rules` (array of object, required, minItems 1, maxItems 1000): The YARA rules to add. Provide at least 1 rule and no more than 1000 rules.
      - `rule_content` (string, required, minLength 1): The raw text content of a YARA rule. The rule must compile successfully to be stored.

## The YaraInsertRulesResponse object

Schemas:
- `YaraInsertRulesResponse` (object): The outcome of an add rules request.
  - The outcome of an add rules request.
  - `reply` (object)
    - `added_rules` (array of string): The names of the rules that were added successfully.
    - `dropped_rules` (array of string): The names of the rules that were dropped because they failed to compile. These rules were not saved.

## The YaraGetRulesRequest object

Schemas:
- `YaraGetRulesRequest` (object): Request to retrieve YARA custom detection rules.
  - Request to retrieve YARA custom detection rules.
  - `request_data` (object, required): The filtering, sorting, and pagination options.
    - `filters` (array of `YaraRuleFilter`): The filter criteria to apply. All filters are combined with a logical AND. For the supported fields and operators, see Additional References.
    - `search_from` (integer, minimum 0, default `0`): The zero-based index of the first result to return.
    - `search_to` (integer, minimum 1, default `100`): The index of the last result to return. `search_to` must be greater than `search_from`, and the resulting page size cannot exceed 100.
    - `sort` (`YaraRuleSort`)
- `YaraRuleFilter` (object): A single filter criterion.
  - A single filter criterion.
  - `field` (string, required, enum: id, name, origin, description, author, created_by, first_seen): The field to filter by.
  - `operator` (string, required, enum: eq, neq, contains, not_contains, gte, lte): The comparison operator to apply. The operators available depend on the field. For the full mapping, see Additional References.
  - `value` (required): The value to compare the field against. Use a string for text fields and a Unix epoch timestamp in milliseconds for `first_seen`.
    - oneOf:
      - (string)
      - (integer)
    - (): The value to compare the field against. Use a string for text fields and a Unix epoch timestamp in milliseconds for `first_seen`.
- `YaraRuleSort` (object): The sorting preference for the results.
  - The sorting preference for the results.
  - `field` (string, required, enum: name, origin, author, created_by, first_seen): The field to sort by. Only `name`, `origin`, `author`, `created_by`, and `first_seen` are sortable.
  - `keyword` (string, required, enum: asc, desc): The sort direction.

## The YaraRuleFilter object

Schemas:
- `YaraRuleFilter` (object): A single filter criterion.
  - A single filter criterion.
  - `field` (string, required, enum: id, name, origin, description, author, created_by, first_seen): The field to filter by.
  - `operator` (string, required, enum: eq, neq, contains, not_contains, gte, lte): The comparison operator to apply. The operators available depend on the field. For the full mapping, see Additional References.
  - `value` (required): The value to compare the field against. Use a string for text fields and a Unix epoch timestamp in milliseconds for `first_seen`.
    - oneOf:
      - (string)
      - (integer)
    - (): The value to compare the field against. Use a string for text fields and a Unix epoch timestamp in milliseconds for `first_seen`.

## The YaraRuleSort object

Schemas:
- `YaraRuleSort` (object): The sorting preference for the results.
  - The sorting preference for the results.
  - `field` (string, required, enum: name, origin, author, created_by, first_seen): The field to sort by. Only `name`, `origin`, `author`, `created_by`, and `first_seen` are sortable.
  - `keyword` (string, required, enum: asc, desc): The sort direction.

## The YaraGetRulesResponse object

Schemas:
- `YaraGetRulesResponse` (object): The YARA rules that match the query.
  - The YARA rules that match the query.
  - `reply` (object)
    - `data` (array of `YaraRule`): The rules matching the query, after pagination is applied.
    - `filter_count` (integer, minimum 0): The number of rules matching the filters, before pagination is applied.
    - `total_count` (integer, minimum 0): The total number of rules stored in the tenant.
- `YaraRule` (object): A YARA custom detection rule.
  - A YARA custom detection rule.
  - `author` (string): The author of the rule, taken from the `author` metadata field in the rule definition.
  - `created_by` (string): The display name of the user who created the rule.
  - `description` (string): The description of the rule, taken from the `description` metadata field in the rule definition.
  - `first_seen` (integer int64): The time the rule was created, as a Unix epoch timestamp in milliseconds.
  - `id` (string): The unique identifier of the rule. Use this value to start a scan or delete the rule.
  - `name` (string): The name of the rule, taken from the rule definition.
  - `origin` (string, enum: public_api, user_upload): The source the rule came from. `public_api` indicates the rule was added through this API, and `user_upload` indicates it was uploaded through the Cortex console. When filtering on this field, use these values, for example `origin` `eq` `public_api`.
  - `rule_content` (string): The raw text content of the YARA rule.

## The YaraRule object

Schemas:
- `YaraRule` (object): A YARA custom detection rule.
  - A YARA custom detection rule.
  - `author` (string): The author of the rule, taken from the `author` metadata field in the rule definition.
  - `created_by` (string): The display name of the user who created the rule.
  - `description` (string): The description of the rule, taken from the `description` metadata field in the rule definition.
  - `first_seen` (integer int64): The time the rule was created, as a Unix epoch timestamp in milliseconds.
  - `id` (string): The unique identifier of the rule. Use this value to start a scan or delete the rule.
  - `name` (string): The name of the rule, taken from the rule definition.
  - `origin` (string, enum: public_api, user_upload): The source the rule came from. `public_api` indicates the rule was added through this API, and `user_upload` indicates it was uploaded through the Cortex console. When filtering on this field, use these values, for example `origin` `eq` `public_api`.
  - `rule_content` (string): The raw text content of the YARA rule.

## The YaraDeleteRulesRequest object

Schemas:
- `YaraDeleteRulesRequest` (object): Request to delete YARA custom detection rules.
  - Request to delete YARA custom detection rules.
  - `request_data` (object, required): The request payload envelope.
    - `rule_ids` (array of string, required, minItems 1, maxItems 1000): The IDs of the rules to delete. Provide at least 1 ID and no more than 1000 IDs. Duplicate values are rejected.

## The YaraDeleteRulesResponse object

Schemas:
- `YaraDeleteRulesResponse` (object): The outcome of a delete rules request.
  - The outcome of a delete rules request.
  - `reply` (object)
    - `deleted_count` (integer, minimum 0): The number of rules that were deleted.
    - `failed_deletions` (array of string): The rule IDs that could not be deleted because they were not found.
    - `status` (string, enum: SUCCESS, PARTIAL, FAILED): The overall outcome of the request. `SUCCESS` means every rule was deleted, `PARTIAL` means some rule IDs were not found, and `FAILED` means none were found.

## The YaraStartScanRequest object

Schemas:
- `YaraStartScanRequest` (object): Request to start an on-demand YARA scan.
  - Request to start an on-demand YARA scan.
  - `request_data` (object, required): The scan definition.
    - `endpoint_ids` (array of string, required, minItems 1, maxItems 2000): The IDs of the endpoints to scan. Provide at least 1 ID and no more than 2000 IDs.
    - `rule_ids` (array of string, required, minItems 1, maxItems 500): The IDs of the YARA rules to scan with. Provide at least 1 ID and no more than 500 IDs. Duplicate values are rejected.
    - `scan_name` (string, required, minLength 1, maxLength 100): A name for the scan, used to identify it in the Cortex console.
    - `scope_content` (array of string, maxItems 50): The file or folder paths to include in or exclude from the scan, up to 50 paths. Required when `scope_type` is provided. Paths must use Windows format with backslashes.
    - `scope_type` (string, enum: include, exclude): Whether `scope_content` lists paths to scan or paths to skip. Required when `scope_content` is provided. When omitted, the scan covers the full file system.

## The YaraStartScanResponse object

Schemas:
- `YaraStartScanResponse` (object): The identifier of the scan that was created.
  - The identifier of the scan that was created.
  - `reply` (object)
    - `action_id` (integer): The ID of the scan action. Use this value to track or abort the scan.

## The YaraAbortScanRequest object

Schemas:
- `YaraAbortScanRequest` (object): Request to abort a running YARA scan.
  - Request to abort a running YARA scan.
  - `request_data` (object, required): The request payload envelope.
    - `action_id` (integer, required, minimum 1): The ID of the scan action to abort, as returned by the Start a YARA scan endpoint.

## The YaraAbortScanResponse object

Schemas:
- `YaraAbortScanResponse` (object): The identifier of the abort action that was created.
  - The identifier of the abort action that was created.
  - `reply` (object)
    - `action_id` (integer): The ID of the abort action. This differs from the ID of the scan being aborted.
