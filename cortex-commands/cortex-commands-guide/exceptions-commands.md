---
tags:
  - cortex-xsiam
  - cortex-xdr
  - cortex-cloud
  - cortex-cloud-runtime
  - cortex-cloud-posture
  - cortex-agentix
---

# Exceptions commands

* [createException](#createexception)
* [getExceptionManagementSettings](#getexceptionmanagementsettings)
* [getGlobalExceptions](#getglobalexceptions)
* [getIssueExceptionRules](#getissueexceptionrules)

### createException

***

Creates an issue exception based on the provided filter rule and justification.

**Required licenses**

This command is available with any Cortex XSIAM, Cortex XDR, and Cortex Cloud licenses.

<details>

<summary>Arguments</summary>

| Argument Name           | Description                                                                                                                                                                                                                                                | Required |
| ----------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------- |
| name                    | The human-readable name for the exception.                                                                                                                                                                                                                 | Required |
| rule                    | A JSON-encoded string representing a filter rule (standard Cortex AND/OR format) defining which issues the exception applies to. Provide only the AND/OR tree. For example: "{"AND":\[{"SEARCH\_FIELD":"id","SEARCH\_TYPE":"EQ","SEARCH\_VALUE":"100"}]}". | Required |
| justification\_text     | The free-text justification explaining why the exception is needed.                                                                                                                                                                                        | Required |
| justification\_category | The category of justification for the exception. Possible values are: Compensating Control, Planned Remediation, Risk Accepted, Vendor Dependency.                                                                                                         | Required |
| expiration\_ts          | The expiration date/time. Accepts relative ('30 days') or absolute ('2026-01-01T00:00:00Z') values.                                                                                                                                                        | Required |
| approver\_email         | The designated approver's email. Required only when the tenant approval workflow is enabled; must match a configured approver.                                                                                                                             | Optional |
| external\_exception\_id | An optional external tracking ID for the exception.                                                                                                                                                                                                        | Optional |
| approval\_justification | A free-text justification for the approval decision.                                                                                                                                                                                                       | Optional |

</details>

<details>

<summary>Outputs</summary>

**Core.IssueException.ExceptionID** _number_

The unique identifier of the created issue exception.

</details>

### getExceptionManagementSettings

***

Returns the issue exception approval settings and the list of configured approvers.

**Required licenses**

This command is available with any Cortex XSIAM, Cortex XDR, and Cortex Cloud licenses.

There are no input arguments for this command.

<details>

<summary>Outputs</summary>

**Core.ExceptionManagementSettings.ApprovalRequired** _boolean_

Whether creating an issue exception requires an approver's decision.

**Core.ExceptionManagementSettings.DisableExceptionEmailApprovalFlow** _boolean_

Whether the email-based approval flow is disabled.

**Core.ExceptionManagementSettings.Approvers.Name** _string_

The display name of the approver.

**Core.ExceptionManagementSettings.Approvers.Email** _string_

The email address of the approver.

</details>

### getGlobalExceptions

***

Returns the full global exceptions configuration applied across endpoints.

**Required licenses**

This command is available with any Cortex XSIAM, Cortex XDR, and Cortex Cloud licenses.

There are no input arguments for this command.

<details>

<summary>Outputs</summary>

**Core.GlobalException.profile\_name** _string_

The name of the global exceptions profile.

**Core.GlobalException.usage\_count** _number_

The number of times the global exceptions profile is used.

**Core.GlobalException.description** _string_

The description of the global exceptions profile.

**Core.GlobalException.creation\_time** _number_

The creation timestamp of the global exceptions profile (epoch milliseconds).

**Core.GlobalException.created\_by** _string_

The user who created the global exceptions profile.

**Core.GlobalException.modification\_time** _number_

The last modification timestamp of the global exceptions profile (epoch milliseconds).

**Core.GlobalException.modules** _unknown_

The exception modules and their configured entries.

</details>

### getIssueExceptionRules

***

Returns a list of issue exception rules based on the provided filter criteria.

**Required licenses**

This command is available with any Cortex XSIAM, Cortex XDR, and Cortex Cloud licenses.

<details>

<summary>Arguments</summary>

| Argument Name  | Description                                                                                                                                                  | Required |
| -------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------ | -------- |
| limit          | The maximum number of exception rules to return. Ignored when 'page' or 'page\_size' is provided. Default is 50.                                             | Optional |
| page\_size     | The number of exception rules to return per page. When provided, manual pagination is used and 'limit' is ignored.                                           | Optional |
| page           | The page number to retrieve (0-based). When provided, manual pagination is used and 'limit' is ignored.                                                      | Optional |
| filter\_object | A JSON string representing a raw filter object. If provided, this overrides all other filter arguments. Cannot be used together with other filter arguments. | Optional |

</details>

<details>

<summary>Outputs</summary>

**Core.ExceptionRule.exception\_id** _number_

The unique identifier of the issue exception rule.

**Core.ExceptionRule.name** _string_

The name of the exception rule.

**Core.ExceptionRule.status** _string_

The status of the exception rule.

**Core.ExceptionRule.rule** _string_

The filter rule defining which issues the exception applies to.

</details>
