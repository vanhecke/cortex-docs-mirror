# Exclusions commands

Path: Cortex Commands Guide > Exclusions commands
Source: https://cortex-docs.paloaltonetworks.com/cortex-commands-guide/cortex-commands-guide/exclusions-commands
Products: cortex-xsiam, cortex-xdr, cortex-cloud, cortex-cloud-runtime, cortex-cloud-posture, cortex-agentix
* [getExclusions](#getexclusions)
* [addExclusion](#addexclusion)
* [deleteExclusion](#deleteexclusion)

### getExclusions

***

Retrieves a list of issue exclusions. If no arguments are provided, all exclusions will be returned.

**Required licenses**

This command is available with any Cortex XSIAM, Cortex XDR, and Cortex Cloud licenses.

**Arguments**

| Argument Name | Description | Required |
| --- | --- | --- |
| filter_object | Filter object for the exclusion. Example: {"filter":{"AND":\[{"SEARCH_FIELD":"alert_category","SEARCH_TYPE":"NEQ","SEARCH_VALUE":"Phishing"}]\}}. | Optional |
| limit | Maximum number of exclusions to return. Default is 20. | Optional |

**Outputs**

**Core.Exclusion.ALERT_WHITELIST_ID** _number_

Exclusion ID.

**Core.Exclusion.ALERT_WHITELIST_MODIFY_TIME** _number_

Exclusion modification time.

**Core.Exclusion.ALERT_WHITELIST_NAME** _string_

Exclusion name.

**Core.Exclusion.ALERT_WHITELIST_HITS** _number_

Exclusion hits count.

**Core.Exclusion.ALERT_WHITELIST_COMMENT** _string_

Exclusion comment.

**Core.Exclusion.ALERT_WHITELIST_USER** _string_

Exclusion user.

**Core.Exclusion.ALERT_WHITELIST_PRETTY_USER** _string_

Exclusion pretty user name.

**Core.Exclusion.ALERT_WHITELIST_STATUS** _string_

Exclusion status.

**Core.Exclusion.ALERT_WHITELIST_BACKWARDS_SCAN_STATUS** _string_

Exclusion backwards scan status.

**Core.Exclusion.ALERT_WHITELIST_MIGRATED_FROM_ANALYTICS** _number_

Whether the exclusion was migrated from analytics.

### addExclusion

***

Adds an alert exclusion rule. Alerts matching the filter criteria will be suppressed moving forward.

**Required licenses**

This command is available with any Cortex XSIAM, Cortex XDR, and Cortex Cloud licenses.

**Arguments**

| Argument Name | Description | Required |
| --- | --- | --- |
| name | Name of the exclusion rule. | Required |
| filter_object | A JSON object defining the filter for the exclusion. | Required |
| status | The status of the exclusion rule. Possible values are: ENABLED, DISABLED. Default is ENABLED. | Optional |

**Outputs**

**Core.Exclusion.rule_id** _number_

The ID of the created exclusion rule.

### deleteExclusion

***

Deletes an alert exclusion rule. Alerts matching the filter criteria will be raised moving forward.

**Required licenses**

This command is available with any Cortex XSIAM, Cortex XDR, and Cortex Cloud licenses.

**Arguments**

| Argument Name | Description | Required |
| --- | --- | --- |
| alert_exclusion_id | The ID of the exclusion rule to delete. | Required |

**Outputs**

**Core.DeletedExclusion.rule_id** _number_

The IDs of the deleted exclusion rules.

***
