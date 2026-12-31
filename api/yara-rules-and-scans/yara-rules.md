# YARA Rules
> Add, list, and delete YARA custom detection rules.
Applies to: XSIAM XDR
src: xsiam-api/yara-rules-and-scans/yara-rules, xdr-api/yara-rules-and-scans/yara-rules

Add, list, and delete the YARA custom detection rules stored in your tenant.

## Add YARA rules

[only XSIAM]

> Adds one or more YARA custom detection rules to your tenant.\
> \
> Submit each rule as raw YARA rule text in the \`rule\_content\` field. Cortex compiles every rule\
> before it is stored. Rules that compile successfully are returned in \`added\_rules\`, and rules that\
> fail to compile are returned in \`dropped\_rules\`. A request can therefore succeed partially: the\
> rules that compile are saved even when other rules in the same request are dropped.\
> \
> Only compilation failures are handled this way. In the following cases, Cortex rejects the whole\
> request with a \`400\` error and saves none of the rules:\
> \
> \* The request contains two or more rules with the same name.\
> \* A rule name in the request already exists in your tenant.\
> \* Saving the rules would take your tenant over 10,000 rules.\
> \* Another import of YARA rules is already in progress. Wait a few seconds, and then retry.\
> \* None of the rules in the request compile.\
> \* The combined size of all rules in the request exceeds 500 KB.\
> \
> Rules added through this endpoint are stored with the origin \`public\_api\`, which distinguishes\
> them from rules uploaded through the Cortex XSIAM console, which are stored with the origin \`user\_upload\`.\
> \
> \{% hint style="info" %\}\
> A single request accepts up to 1000 rules, with a combined size of up to 500 KB for all rules in\
> the request. A tenant can store up to 10,000 rules in total.\
> \{% endhint %\}\
> \
> Required licenses: Requires Cortex XSIAM Enterprise, Premium, or any other Cortex XSIAM license that includes endpoints.\
> \
> \*\*Required permission:\*\* Detections > Rules > View/Edit

[/only]

[only XDR]

> Adds one or more YARA custom detection rules to your tenant.\
> \
> Submit each rule as raw YARA rule text in the \`rule\_content\` field. Cortex compiles every rule\
> before it is stored. Rules that compile successfully are returned in \`added\_rules\`, and rules that\
> fail to compile are returned in \`dropped\_rules\`. A request can therefore succeed partially: the\
> rules that compile are saved even when other rules in the same request are dropped.\
> \
> Only compilation failures are handled this way. In the following cases, Cortex rejects the whole\
> request with a \`400\` error and saves none of the rules:\
> \
> \* The request contains two or more rules with the same name.\
> \* A rule name in the request already exists in your tenant.\
> \* Saving the rules would take your tenant over 10,000 rules.\
> \* Another import of YARA rules is already in progress. Wait a few seconds, and then retry.\
> \* None of the rules in the request compile.\
> \* The combined size of all rules in the request exceeds 500 KB.\
> \
> Rules added through this endpoint are stored with the origin \`public\_api\`, which distinguishes\
> them from rules uploaded through the Cortex XDR console, which are stored with the origin \`user\_upload\`.\
> \
> \{% hint style="info" %\}\
> A single request accepts up to 1000 rules, with a combined size of up to 500 KB for all rules in\
> the request. A tenant can store up to 10,000 rules in total.\
> \{% endhint %\}\
> \
> Required licenses: Requires a Cortex XDR license that includes endpoints.\
> \
> \*\*Required permission:\*\* Detections > Rules > View/Edit

[/only]

Server: `https://api-yourfqdn`

Authentication:
- `api-key-header-authorization` (type apiKey, in header, name Authorization): The API key.
- `api-key-header-x-xdr-auth-id` (type apiKey, in header, name x-xdr-auth-id): The API key ID.

Tag `YARA Rules`

**POST** `/public_api/v1/yara/insert/` (insertYaraRules)
Request body (application/json, required): The YARA rules to add.:
- `YaraInsertRulesRequest`
Responses:
- 200: The request was processed. Review `added_rules` and `dropped_rules` to confirm the outcome for each rule. Rules in `dropped_rules` failed to compile and were not saved.
  - `YaraInsertRulesResponse`
- 400: Bad request. The request was malformed or contained invalid parameters.
  - `ErrorResponse`
- 401: Unauthorized. Authentication credentials are missing or invalid.
  - `ErrorResponse`
- 402: Payment required. Your tenant does not have the required license, or the YARA rules and scans feature is not enabled.
  - `ErrorResponse`
- 403: Forbidden. The API key does not have the required permissions.
  - `ErrorResponse`
- 500: Internal server error.
  - `ErrorResponse`

Schemas:
- `YaraInsertRulesRequest` (object): Request to add YARA custom detection rules.
  - Request to add YARA custom detection rules.
  - `request_data` (object, required): The request payload envelope.
    - `rules` (array of object, required, minItems 1, maxItems 1000): The YARA rules to add. Provide at least 1 rule and no more than 1000 rules.
      - `rule_content` (string, required, minLength 1): The raw text content of a YARA rule. The rule must compile successfully to be stored.
- `YaraInsertRulesResponse` (object): The outcome of an add rules request.
  - The outcome of an add rules request.
  - `reply` (object)
    - `added_rules` (array of string): The names of the rules that were added successfully.
    - `dropped_rules` (array of string): The names of the rules that were dropped because they failed to compile. These rules were not saved.
- `ErrorResponse` (object): Standard error response returned when a request fails.
  - Standard error response returned when a request fails.
  - `reply` (object): Error details container.
    - `err_code` (integer): Numeric error code identifying the type of error.
    - `err_extra` (string): Additional context about the error, if available.
    - `err_msg` (string): Human-readable error message describing what went wrong.

## Get YARA rules

[only XSIAM]

> Returns the YARA custom detection rules stored in your tenant, with optional filtering, sorting,\
> and pagination.\
> \
> The response includes the rule ID that you pass to the Start a YARA scan and Delete YARA rules\
> endpoints. Use \`total\_count\` to see how many rules exist in the tenant and \`filter\_count\` to see\
> how many match your filters before pagination is applied.\
> \
> For the fields you can filter and sort on, and the operators each field supports, see\
> \[Additional References]\(https://app.gitbook.com/s/1ZrobAtcwfCDWAJAWeuj/yara-rules-and-scans/yara-papi-tables).\
> \
> Required licenses: Requires Cortex XSIAM Enterprise, Premium, or any other Cortex XSIAM license that includes endpoints.\
> \
> \*\*Required permission:\*\* Detections > Rules > View

[/only]

[only XDR]

> Returns the YARA custom detection rules stored in your tenant, with optional filtering, sorting,\
> and pagination.\
> \
> The response includes the rule ID that you pass to the Start a YARA scan and Delete YARA rules\
> endpoints. Use \`total\_count\` to see how many rules exist in the tenant and \`filter\_count\` to see\
> how many match your filters before pagination is applied.\
> \
> For the fields you can filter and sort on, and the operators each field supports, see\
> \[Additional References]\(https://app.gitbook.com/s/FK89utN7l3ilSek2DmU5/yara-rules-and-scans/yara-papi-tables).\
> \
> Required licenses: Requires a Cortex XDR license that includes endpoints.\
> \
> \*\*Required permission:\*\* Detections > Rules > View

[/only]

Server: `https://api-yourfqdn`

Authentication:
- `api-key-header-authorization` (type apiKey, in header, name Authorization): The API key.
- `api-key-header-x-xdr-auth-id` (type apiKey, in header, name x-xdr-auth-id): The API key ID.

Tag `YARA Rules`

**POST** `/public_api/v1/yara/get/` (getYaraRules)
Request body (application/json, required): The filtering, sorting, and pagination options.:
- `YaraGetRulesRequest`
Responses:
- 200: Successful response containing the rules that match the query.
  - `YaraGetRulesResponse`
- 400: Bad request. The request was malformed or contained invalid parameters.
  - `ErrorResponse`
- 401: Unauthorized. Authentication credentials are missing or invalid.
  - `ErrorResponse`
- 402: Payment required. Your tenant does not have the required license, or the YARA rules and scans feature is not enabled.
  - `ErrorResponse`
- 403: Forbidden. The API key does not have the required permissions.
  - `ErrorResponse`
- 500: Internal server error.
  - `ErrorResponse`

Schemas:
- `YaraGetRulesRequest` (object): Request to retrieve YARA custom detection rules.
  - Request to retrieve YARA custom detection rules.
  - `request_data` (object, required): The filtering, sorting, and pagination options.
    - `filters` (array of `YaraRuleFilter`): The filter criteria to apply. All filters are combined with a logical AND. For the supported fields and operators, see Additional References.
    - `search_from` (integer, minimum 0, default `0`): The zero-based index of the first result to return.
    - `search_to` (integer, minimum 1, default `100`): The index of the last result to return. `search_to` must be greater than `search_from`, and the resulting page size cannot exceed 100.
    - `sort` (`YaraRuleSort`)
- `YaraGetRulesResponse` (object): The YARA rules that match the query.
  - The YARA rules that match the query.
  - `reply` (object)
    - `data` (array of `YaraRule`): The rules matching the query, after pagination is applied.
    - `filter_count` (integer, minimum 0): The number of rules matching the filters, before pagination is applied.
    - `total_count` (integer, minimum 0): The total number of rules stored in the tenant.
- `ErrorResponse` (object): Standard error response returned when a request fails.
  - Standard error response returned when a request fails.
  - `reply` (object): Error details container.
    - `err_code` (integer): Numeric error code identifying the type of error.
    - `err_extra` (string): Additional context about the error, if available.
    - `err_msg` (string): Human-readable error message describing what went wrong.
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

## Delete YARA rules

[only XSIAM]

> Deletes one or more YARA custom detection rules by rule ID.\
> \
> Use the Get YARA rules endpoint to retrieve the rule IDs. Cortex deletes every rule ID that it\
> finds and reports the rule IDs it could not find in \`failed\_deletions\`, so a request can succeed\
> partially. The \`status\` field summarizes the outcome:\
> \
> \| Status | Meaning |\
> \| --- | --- |\
> \| \`SUCCESS\` | Every requested rule was deleted. |\
> \| \`PARTIAL\` | Some rules were deleted and some rule IDs were not found. |\
> \| \`FAILED\` | None of the requested rule IDs were found. |\
> \
> \{% hint style="warning" %\}\
> Deleting a rule is permanent. Scans that are already running continue with the rule definitions\
> they started with, but the rule is no longer available for new scans.\
> \{% endhint %\}\
> \
> Required licenses: Requires Cortex XSIAM Enterprise, Premium, or any other Cortex XSIAM license that includes endpoints.\
> \
> \*\*Required permission:\*\* Detections > Rules > View/Edit

[/only]

[only XDR]

> Deletes one or more YARA custom detection rules by rule ID.\
> \
> Use the Get YARA rules endpoint to retrieve the rule IDs. Cortex deletes every rule ID that it\
> finds and reports the rule IDs it could not find in \`failed\_deletions\`, so a request can succeed\
> partially. The \`status\` field summarizes the outcome:\
> \
> \| Status | Meaning |\
> \| --- | --- |\
> \| \`SUCCESS\` | Every requested rule was deleted. |\
> \| \`PARTIAL\` | Some rules were deleted and some rule IDs were not found. |\
> \| \`FAILED\` | None of the requested rule IDs were found. |\
> \
> \{% hint style="warning" %\}\
> Deleting a rule is permanent. Scans that are already running continue with the rule definitions\
> they started with, but the rule is no longer available for new scans.\
> \{% endhint %\}\
> \
> Required licenses: Requires a Cortex XDR license that includes endpoints.\
> \
> \*\*Required permission:\*\* Detections > Rules > View/Edit

[/only]

Server: `https://api-yourfqdn`

Authentication:
- `api-key-header-authorization` (type apiKey, in header, name Authorization): The API key.
- `api-key-header-x-xdr-auth-id` (type apiKey, in header, name x-xdr-auth-id): The API key ID.

Tag `YARA Rules`

**POST** `/public_api/v1/yara/delete/` (deleteYaraRules)
Request body (application/json, required): The IDs of the rules to delete.:
- `YaraDeleteRulesRequest`
Responses:
- 200: The request was processed. Review `status` and `failed_deletions` to confirm the outcome.
  - `YaraDeleteRulesResponse`
- 400: Bad request. The request was malformed or contained invalid parameters.
  - `ErrorResponse`
- 401: Unauthorized. Authentication credentials are missing or invalid.
  - `ErrorResponse`
- 402: Payment required. Your tenant does not have the required license, or the YARA rules and scans feature is not enabled.
  - `ErrorResponse`
- 403: Forbidden. The API key does not have the required permissions.
  - `ErrorResponse`
- 500: Internal server error.
  - `ErrorResponse`

Schemas:
- `YaraDeleteRulesRequest` (object): Request to delete YARA custom detection rules.
  - Request to delete YARA custom detection rules.
  - `request_data` (object, required): The request payload envelope.
    - `rule_ids` (array of string, required, minItems 1, maxItems 1000): The IDs of the rules to delete. Provide at least 1 ID and no more than 1000 IDs. Duplicate values are rejected.
- `YaraDeleteRulesResponse` (object): The outcome of a delete rules request.
  - The outcome of a delete rules request.
  - `reply` (object)
    - `deleted_count` (integer, minimum 0): The number of rules that were deleted.
    - `failed_deletions` (array of string): The rule IDs that could not be deleted because they were not found.
    - `status` (string, enum: SUCCESS, PARTIAL, FAILED): The overall outcome of the request. `SUCCESS` means every rule was deleted, `PARTIAL` means some rule IDs were not found, and `FAILED` means none were found.
- `ErrorResponse` (object): Standard error response returned when a request fails.
  - Standard error response returned when a request fails.
  - `reply` (object): Error details container.
    - `err_code` (integer): Numeric error code identifying the type of error.
    - `err_extra` (string): Additional context about the error, if available.
    - `err_msg` (string): Human-readable error message describing what went wrong.
