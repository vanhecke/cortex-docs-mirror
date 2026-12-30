# Endpoint commands

Path: Cortex Commands Guide > Endpoint commands
Source: https://cortex-docs.paloaltonetworks.com/cortex-commands-guide/cortex-commands-guide/endpoint-commands
Products: cortex-xsiam, cortex-xdr, cortex-cloud, cortex-cloud-runtime, cortex-cloud-posture, cortex-agentix
Part: 4 of 4
### terminateProcess

***

Terminates a process on an agent by its instance ID.

> **Note:** ### Note
>
> **Note:** This is a polling command.

**Required licenses**

This command requires one of the following licenses:

* Cortex XSIAM Premium/Enterprise
* Cortex XDR (all licenses)
* Cloud Runtime Security

**Arguments**

| Argument Name | Description | Required |
| --- | --- | --- |
| agent_id | The agent (endpoint) ID on which to terminate the process. Agent IDs can be obtained using the getEndpoints command. | Required |
| instance_id | A comma-separated list of process instance IDs to terminate. | Required |
| process_name | The name of the process being terminated. Used in the human-readable output. | Optional |
| alert_id | Links the response action to the case that triggered it. | Optional |
| interval_in_seconds | Seconds to wait between polling cycles. Default is 10. | Optional |
| timeout_in_seconds | Maximum polling duration in seconds. Default is 600. | Optional |

**Outputs**

**Core.TerminateProcess(val.action_id &amp;&amp; val.action_id == obj.action_id).action_id** _number_

The group action ID returned for the terminate request.

**Core.GetActionStatus.action_id** _number_

The specified action ID.

**Core.GetActionStatus.endpoint_id** _string_

Endpoint ID.

**Core.GetActionStatus.status** _string_

The status of the specific endpoint ID.

**Core.GetActionStatus.error_description** _string_

Description of the error if the action failed.

**Core.GetActionStatus.ErrorReasons.bucket** _string_

The bucket in which the error occurred.

**Core.GetActionStatus.ErrorReasons.file_name** _string_

The name of the file that caused the error.

**Core.GetActionStatus.ErrorReasons.file_path** _string_

The path of the file that caused the error.

**Core.GetActionStatus.ErrorReasons.file_size** _number_

The size of the file that caused the error.

**Core.GetActionStatus.ErrorReasons.missing_files** _unknown_

The missing files that caused the error.

**Core.GetActionStatus.ErrorReasons.errorData** _string_

The error reason data.

**Core.GetActionStatus.ErrorReasons.terminated_by** _string_

The instance ID which terminated the action and caused the error.

**Core.GetActionStatus.ErrorReasons.errorDescription** _string_

The error reason description.

**Core.GetActionStatus.ErrorReasons.terminate_result.path** _string_

The path of the file the terminate action targeted.

**Core.GetActionStatus.ErrorReasons.terminate_result.status** _number_

The terminate result status code for the file.

### getYaraRules

***

Returns a list of YARA rules based on the provided filter criteria.

> **Note:** ### Note
>
> **Note:** This command has a Quick Action: List YARA Rules.

**Required licenses**

This command requires one of the following licenses:

* Cortex XSIAM Premium/Enterprise
* Cortex XDR (all licenses)
* Cloud Runtime Security

**Arguments**

| Argument Name | Description | Required |
| --- | --- | --- |
| filter_field | The field to filter rules by. Each field supports only a subset of the operators: id (EQUALS, NOT_EQUALS); name, origin, author, created_by (EQUALS, NOT_EQUALS, CONTAINS, NOT_CONTAINS); description (CONTAINS, NOT_CONTAINS); first_seen (GTE, LTE). Possible values are: id, name, origin, description, author, created_by, first_seen. | Optional |
| filter_operator | The operator used to compare the filter field against the filter value. The supported operators depend on the selected filter_field. Possible values are: EQUALS, NOT_EQUALS, CONTAINS, NOT_CONTAINS, GTE, LTE. | Optional |
| filter_value | The value to match against the filter field. For the first_seen date field, accepts relative (for example, "7 days ago") or absolute ISO (for example, "2023-01-01T00:00:00Z") forms. | Optional |
| filters_json | A JSON-encoded string representing a full filter array for multi-condition queries. Cannot be combined with filter_field, filter_operator, or filter_value. | Optional |
| sort_field | The field to sort the results by. Possible values are: author, created_by, first_seen, name, origin. | Optional |
| sort_order | The order in which to sort the results. Possible values are: asc, desc. | Optional |
| limit | The maximum number of results to return. Default is 50. | Optional |
| page_size | The number of results per page. | Optional |
| page | The page number to retrieve. | Optional |

**Outputs**

**Core.YaraRule.TotalCount** _number_

Total rules in the tenant.

**Core.YaraRule.FilterCount** _number_

Rules matching the current filter.

**Core.YaraRule.Rules.ID** _string_

Platform UUID of the rule.

**Core.YaraRule.Rules.Name** _string_

Rule name.

**Core.YaraRule.Rules.Origin** _string_

Ingestion channel.

**Core.YaraRule.Rules.FirstSeen** _number_

Upload timestamp (epoch ms).

**Core.YaraRule.Rules.Description** _string_

Rule description.

**Core.YaraRule.Rules.Author** _string_

Rule author (from metadata).

**Core.YaraRule.Rules.CreatedBy** _string_

Uploader identity.

**Core.YaraRule.Rules.RuleContent** _string_

Raw text of the YARA rule.

### deleteYaraRules

***

Deletes the specified YARA rules by their platform-generated identifiers.

> **Note:** ### Note
>
> **Note:** This command has a Quick Action: Delete YARA Rule(s).

**Required licenses**

This command requires one of the following licenses:

* Cortex XSIAM Premium/Enterprise
* Cortex XDR (all licenses)
* Cloud Runtime Security

**Arguments**

| Argument Name | Description | Required |
| --- | --- | --- |
| rule_ids | A comma-separated list of the platform-generated UUIDs of the YARA rules to delete. | Required |

**Outputs**

**Core.YaraRuleDelete.Status** _string_

The status of the bulk delete.

**Core.YaraRuleDelete.DeletedCount** _number_

Count of rules successfully deleted.

**Core.YaraRuleDelete.FailedDeletions** _string_

IDs that could not be deleted.

### addYaraRules

***

Adds one or more YARA rules. Rules that fail server-side validation are reported as dropped.

> **Note:** ### Note
>
> **Note:** This command has a Quick Action: Add YARA Rule(s).

**Required licenses**

This command requires one of the following licenses:

* Cortex XSIAM Premium/Enterprise
* Cortex XDR (all licenses)
* Cloud Runtime Security

**Arguments**

| Argument Name | Description | Required |
| --- | --- | --- |
| rule_content | The raw text of the YARA rule(s) to add. | Optional |
| rules_json | A JSON-encoded array of objects, each with a rule_content field, for adding multiple rules. | Optional |

**Outputs**

**Core.YaraRuleAdd.AddedRules** _string_

Names of rules validated and added.

**Core.YaraRuleAdd.DroppedRules** _string_

Names of rules dropped during validation.

### startYaraScan

***

Starts a YARA scan on the selected endpoints and returns an action ID. Ineligible endpoints (non-Windows, agent version below 9.4, disconnected, or with an in-flight scan) are discarded by the platform.

> **Note:** ### Note
>
> **Note:** This command has a Quick Action: Run YARA scan.

**Required licenses**

This command requires one of the following licenses:

* Cortex XSIAM Premium/Enterprise
* Cortex XDR (all licenses)
* Cloud Runtime Security

**Arguments**

| Argument Name | Description | Required |
| --- | --- | --- |
| rule_ids | A comma-separated list of the UUIDs of the YARA rules to run. A maximum of 500 rules per scan is allowed. | Required |
| endpoint_ids | A comma-separated list of the endpoint IDs to scan. | Required |
| scan_name | A name for the scan. A maximum of 100 characters is allowed. | Required |
| scope_type | Whether the scope_content paths are included in or excluded from the scan. Possible values are: include, exclude. | Optional |
| scope_content | A comma-separated list of file or folder paths (wildcards allowed) that define the scan scope. Requires scope_type. | Optional |

**Outputs**

**Core.YaraScan.ActionID** _number_

Action handle for the scan (use to track status or abort).

### abortYaraScan

***

Aborts a running YARA scan identified by its action ID.

> **Note:** ### Note
>
> **Note:** This command has a Quick Action: Abort YARA Scan.

**Required licenses**

This command requires one of the following licenses:

* Cortex XSIAM Premium/Enterprise
* Cortex XDR (all licenses)
* Cloud Runtime Security

**Arguments**

| Argument Name | Description | Required |
| --- | --- | --- |
| action_id | The ID of the scan action to abort. | Required |

**Outputs**

**Core.YaraScanAbort.ActionID** _number_

The ID of the created abort action.
