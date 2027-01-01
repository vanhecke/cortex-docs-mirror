# Exclusions commands
Applies to: XSIAM XDR CLOUD CLOUD-RT CLOUD-PM AGENTIX
src: cortex-commands-guide/cortex-commands-guide/exclusions-commands

* getExclusions
* addExclusion
* deleteExclusion

### getExclusions

Retrieves a list of issue exclusions. If no arguments are provided, all exclusions will be returned.

**Required licenses**

[shared B0064]

**Arguments**

| Argument Name | Description | Required |
|---|---|---|
| filter\_object | Filter object for the exclusion. Example: {"filter":{"AND":\[{"SEARCH\_FIELD":"alert\_category","SEARCH\_TYPE":"NEQ","SEARCH\_VALUE":"Phishing"}]\}}. | Optional |
| limit | Maximum number of exclusions to return. Default is 20. | Optional |

**Outputs**

**Core.Exclusion.ALERT\_WHITELIST\_ID** _number_

Exclusion ID.

**Core.Exclusion.ALERT\_WHITELIST\_MODIFY\_TIME** _number_

Exclusion modification time.

**Core.Exclusion.ALERT\_WHITELIST\_NAME** _string_

Exclusion name.

**Core.Exclusion.ALERT\_WHITELIST\_HITS** _number_

Exclusion hits count.

**Core.Exclusion.ALERT\_WHITELIST\_COMMENT** _string_

Exclusion comment.

**Core.Exclusion.ALERT\_WHITELIST\_USER** _string_

Exclusion user.

**Core.Exclusion.ALERT\_WHITELIST\_PRETTY\_USER** _string_

Exclusion pretty user name.

**Core.Exclusion.ALERT\_WHITELIST\_STATUS** _string_

Exclusion status.

**Core.Exclusion.ALERT\_WHITELIST\_BACKWARDS\_SCAN\_STATUS** _string_

Exclusion backwards scan status.

**Core.Exclusion.ALERT\_WHITELIST\_MIGRATED\_FROM\_ANALYTICS** _number_

Whether the exclusion was migrated from analytics.

### addExclusion

Adds an alert exclusion rule. Alerts matching the filter criteria will be suppressed moving forward.

**Required licenses**

[shared B0064]

**Arguments**

| Argument Name | Description | Required |
|---|---|---|
| name | Name of the exclusion rule. | Required |
| filter\_object | A JSON object defining the filter for the exclusion. | Required |
| status | The status of the exclusion rule. Possible values are: ENABLED, DISABLED. Default is ENABLED. | Optional |

**Outputs**

**Core.Exclusion.rule\_id** _number_

The ID of the created exclusion rule.

### deleteExclusion

Deletes an alert exclusion rule. Alerts matching the filter criteria will be raised moving forward.

**Required licenses**

[shared B0064]

**Arguments**

| Argument Name | Description | Required |
|---|---|---|
| alert\_exclusion\_id | The ID of the exclusion rule to delete. | Required |

**Outputs**

**Core.DeletedExclusion.rule\_id** _number_

The IDs of the deleted exclusion rules.
