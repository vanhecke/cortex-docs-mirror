---
tags:
  - cortex-xsiam
  - cortex-xdr
  - cortex-cloud
  - cortex-cloud-runtime
  - cortex-cloud-posture
  - cortex-agentix
---

# Exclusions commands

* [getExclusions](#getexclusions)
* [addExclusion](#addexclusion)
* [deleteExclusion](#deleteexclusion)

### getExclusions

***

Retrieves a list of issue exclusions. If no arguments are provided, all exclusions will be returned.

**Required licenses**

This command is available with any Cortex XSIAM, Cortex XDR, and Cortex Cloud licenses.

<details>

<summary>Arguments</summary>

| Argument Name  | Description                                                                                                                                           | Required |
| -------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------- | -------- |
| filter\_object | Filter object for the exclusion. Example: {"filter":{"AND":\[{"SEARCH\_FIELD":"alert\_category","SEARCH\_TYPE":"NEQ","SEARCH\_VALUE":"Phishing"}]\}}. | Optional |
| limit          | Maximum number of exclusions to return. Default is 20.                                                                                                | Optional |

</details>

<details>

<summary>Outputs</summary>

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

</details>

### addExclusion

***

Adds an alert exclusion rule. Alerts matching the filter criteria will be suppressed moving forward.

**Required licenses**

This command is available with any Cortex XSIAM, Cortex XDR, and Cortex Cloud licenses.

<details>

<summary>Arguments</summary>

| Argument Name  | Description                                                                                   | Required |
| -------------- | --------------------------------------------------------------------------------------------- | -------- |
| name           | Name of the exclusion rule.                                                                   | Required |
| filter\_object | A JSON object defining the filter for the exclusion.                                          | Required |
| status         | The status of the exclusion rule. Possible values are: ENABLED, DISABLED. Default is ENABLED. | Optional |

</details>

<details>

<summary>Outputs</summary>

**Core.Exclusion.rule\_id** _number_

The ID of the created exclusion rule.

</details>

### deleteExclusion

***

Deletes an alert exclusion rule. Alerts matching the filter criteria will be raised moving forward.

**Required licenses**

This command is available with any Cortex XSIAM, Cortex XDR, and Cortex Cloud licenses.

<details>

<summary>Arguments</summary>

| Argument Name        | Description                             | Required |
| -------------------- | --------------------------------------- | -------- |
| alert\_exclusion\_id | The ID of the exclusion rule to delete. | Required |

</details>

<details>

<summary>Outputs</summary>

**Core.DeletedExclusion.rule\_id** _number_

The IDs of the deleted exclusion rules.

</details>

***
