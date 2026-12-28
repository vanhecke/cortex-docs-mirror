---
tags:
  - cortex-xsiam
  - cortex-xdr
  - cortex-cloud
  - cortex-cloud-runtime
  - cortex-cloud-posture
  - cortex-agentix
---

# BIOC commands

* [getBIOCRules](#getbiocrules)
* [createBIOCRule](#createbiocrule)
* [deleteBIOCRule](#deletebiocrule)
* [setBIOCRule](#setbiocrule)

### getBIOCRules

***

Returns a list of BIOC rules based on the provided filter criteria.

**Required licenses**

This command is available with any Cortex XSIAM, Cortex XDR, and Cortex Cloud licenses.

<details>

<summary>Arguments</summary>

| Argument Name                   | Description                                                                                                                                                                                                                                                                                            | Required |
| ------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | -------- |
| rule\_id                        | The ID of the BIOC rule to filter by.                                                                                                                                                                                                                                                                  | Optional |
| name                            | The name of the BIOC rule to filter by. Supports partial matching.                                                                                                                                                                                                                                     | Optional |
| indicator                       | The indicator text of the BIOC rule to filter by. Supports partial matching.                                                                                                                                                                                                                           | Optional |
| severity                        | The severity level. Supports predefined values or the 'SEV\_XXX\_NAME' format (e.g., SEV\_050\_CRITICAL). Possible values are: info, low, medium, high, critical, unknown.                                                                                                                             | Optional |
| type                            | The category type of the BIOC rule. Possible values are: Collection, Credential Access, Discovery, Dropper, Evasion, Execution, Exfiltration, File Privilege Manipulation, File Type Obfuscation, Infiltration, Lateral Movement, Other, Persistence, Privilege Escalation, Reconnaissance, Tampering. | Optional |
| status                          | The status of the BIOC rule. Possible values are: Enabled, Disabled, Detection Disabled, Prevention Disabled.                                                                                                                                                                                          | Optional |
| is\_xql                         | Whether the BIOC rule uses XQL. Possible values are: true, false.                                                                                                                                                                                                                                      | Optional |
| comment                         | The comment on the BIOC rule to filter by. Supports partial matching.                                                                                                                                                                                                                                  | Optional |
| status                          | The status of the BIOC rule.                                                                                                                                                                                                                                                                           | Optional |
| mitre\_technique\_id\_and\_name | The MITRE technique ID and name to filter by. Supports partial matching.                                                                                                                                                                                                                               | Optional |
| mitre\_tactic\_id\_and\_name    | The MITRE tactic ID and name to filter by. Supports partial matching.                                                                                                                                                                                                                                  | Optional |
| filter\_json                    | <p>A JSON-encoded filter object to append additional filter conditions.<br><br>Example: [{"field":"rule_id","operator":"EQ","value":1}].</p>                                                                                                                                                           | Optional |
| filter\_object                  | <p>A JSON-encoded webapp filter object. When provided, overrides all other filter arguments.<br><br>Example: {"AND":[{"SEARCH_FIELD":"RULE_NAME","SEARCH_TYPE":"CONTAINS","SEARCH_VALUE":"test"}]}.</p>                                                                                                |          |
| extra\_data                     | Whether to include extra data in the response. Possible values are: true, false.                                                                                                                                                                                                                       | Optional |
| limit                           | The maximum number of results to return. Ignored when 'page' or 'page\_size' is provided. Default is 50.                                                                                                                                                                                               | Optional |
| page\_size                      | The number of results to return per page. When provided, manual pagination is used and 'limit' is ignored.                                                                                                                                                                                             | Optional |
| page                            | The page number to retrieve (0-based). When provided, manual pagination is used and 'limit' is ignored.                                                                                                                                                                                                | Optional |

</details>

<details>

<summary>Outputs</summary>

**Core.BIOC.rule\_id** _number_

The unique identifier of the BIOC rule.

**Core.BIOC.global\_rule\_id** _string_

The global unique identifier of the BIOC rule.

**Core.BIOC.name** _string_

The name of the BIOC rule.

**Core.BIOC.type** _string_

The category type of the BIOC rule.

**Core.BIOC.severity** _string_

The severity of the BIOC rule.

**Core.BIOC.status** _string_

The status of the BIOC rule.

**Core.BIOC.is\_xql** _boolean_

Whether the BIOC rule uses XQL.

**Core.BIOC.comment** _string_

The comment on the BIOC rule.

**Core.BIOC.source** _string_

The source of the BIOC rule.

**Core.BIOC.mitre\_tactic\_id\_and\_name** _string_

The MITRE tactic ID and name.

**Core.BIOC.mitre\_technique\_id\_and\_name** _string_

The MITRE technique ID and name.

**Core.BIOC.number\_of\_issues** _number_

The number of times the rule has been triggered.

**Core.BIOC.total\_exceptions** _number_

The total number of exceptions for the rule.

**Core.BIOC.creation\_time** _number_

The insertion timestamp of the BIOC rule in milliseconds.

**Core.BIOC.modification\_time** _number_

The last modification timestamp of the BIOC rule in milliseconds.

**Core.BIOC.status\_changed\_by** _string_

The user who last changed the rule status.

**Core.BIOC.status\_changed\_at** _number_

The timestamp when the rule status was last changed in milliseconds.

**Core.BIOC.is\_preventable** _boolean_

Whether the BIOC rule supports prevention mode.

**Core.BIOC.indicator\_text** _unknown_

The indicator text of the BIOC rule.

**Core.BIOC.indicator** _unknown_

The raw indicator definition of the BIOC rule.

**Core.BIOC.xql** _unknown_

The XQL query of the BIOC rule, if applicable.

</details>

### createBIOCRule

***

Creates a Behavioral Indicator of Compromise (BIOC) rule that triggers an issue when the specified behavior pattern is observed.

**Required licenses**

This command is available with any Cortex XSIAM, Cortex XDR, and Cortex Cloud licenses.

<details>

<summary>Arguments</summary>

| Argument Name                   | Description                                                                                                                                                                | Required |
| ------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------- |
| name                            | The name of the BIOC rule.                                                                                                                                                 | Required |
| severity                        | The severity level. Supports predefined values or the 'SEV\_XXX\_NAME' format (e.g., SEV\_050\_CRITICAL). Possible values are: info, low, medium, high, critical, unknown. | Required |
| type                            | The type of the BIOC rule.                                                                                                                                                 | Required |
| is\_xql                         | Whether the BIOC rule uses XQL. Possible values are: true, false.                                                                                                          | Optional |
| comment                         | A comment for the BIOC rule.                                                                                                                                               | Optional |
| status                          | The status of the BIOC rule.                                                                                                                                               | Optional |
| indicator                       | The indicator pattern of the BIOC rule.                                                                                                                                    | Required |
| mitre\_technique\_id\_and\_name | The MITRE technique ID and name.                                                                                                                                           | Optional |
| mitre\_tactic\_id\_and\_name    | The MITRE tactic ID and name.                                                                                                                                              | Optional |

</details>

<details>

<summary>Outputs</summary>

**Core.BIOC.rule\_id** _string_

The ID of the created/set BIOC rule.

</details>

### deleteBIOCRule

***

Deletes Behavioral Indicator of Compromise (BIOC) rules matching the specified filters. If multiple rules match, all of them are deleted.

**Required licenses**

This command is available with any Cortex XSIAM, Cortex XDR, and Cortex Cloud licenses.

<details>

<summary>Arguments</summary>

| Argument Name                   | Description                                                       | Required |
| ------------------------------- | ----------------------------------------------------------------- | -------- |
| rule\_id                        | The ID(s) of the BIOC rule(s) to delete.                          | Optional |
| name                            | The name of the BIOC rule to delete.                              | Optional |
| severity                        | The severity of the BIOC rule to delete.                          | Optional |
| type                            | The type of the BIOC rule to delete.                              | Optional |
| is\_xql                         | Whether the BIOC rule uses XQL. Possible values are: true, false. | Optional |
| comment                         | A comment for the BIOC rule to delete.                            | Optional |
| status                          | The status of the BIOC rule to delete.                            | Optional |
| indicator                       | The indicator pattern of the BIOC rule to delete.                 | Optional |
| mitre\_technique\_id\_and\_name | The MITRE technique ID and name of the BIOC rule to delete.       | Optional |
| mitre\_tactic\_id\_and\_name    | The MITRE tactic ID and name of the BIOC rule to delete.          | Optional |

</details>

There are no outputs for this command.

### setBIOCRule

***

Sets an existing Behavioral Indicator of Compromise (BIOC) rule. Only the fields provided are changed.

**Required licenses**

This command is available with any Cortex XSIAM, Cortex XDR, and Cortex Cloud licenses.

<details>

<summary>Arguments</summary>

| Argument Name                   | Description                                                                                                                                                                | Required |
| ------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------- |
| rule\_id                        | The ID of the BIOC rule to set.                                                                                                                                            | Required |
| name                            | The name of the BIOC rule.                                                                                                                                                 | Optional |
| severity                        | The severity level. Supports predefined values or the 'SEV\_XXX\_NAME' format (e.g., SEV\_050\_CRITICAL). Possible values are: info, low, medium, high, critical, unknown. | Optional |
| type                            | The type of the BIOC rule.                                                                                                                                                 | Optional |
| is\_xql                         | Whether the BIOC rule uses XQL. Possible values are: true, false.                                                                                                          | Optional |
| comment                         | A comment for the BIOC rule.                                                                                                                                               | Optional |
| status                          | The status of the BIOC rule.                                                                                                                                               | Optional |
| indicator                       | The indicator pattern of the BIOC rule.                                                                                                                                    | Optional |
| mitre\_technique\_id\_and\_name | The MITRE technique ID and name.                                                                                                                                           | Optional |
| mitre\_tactic\_id\_and\_name    | The MITRE tactic ID and name.                                                                                                                                              | Optional |

</details>

There are no outputs for this command.
