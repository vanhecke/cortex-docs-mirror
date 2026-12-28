---
tags:
  - cortex-xsiam
  - cortex-xdr
  - cortex-cloud
  - cortex-cloud-runtime
  - cortex-cloud-posture
  - cortex-agentix
---

# Issues commands

* [listIssues](#listissues)
* [updateIssue](#updateissue)
* [getIssueRecommendations](#getissuerecommendations)
* [getRawAlerts](#getrawalerts)
* [getHealthIssues](#gethealthissues)

### listIssues

***

Returns a list of issues and their metadata, filtered by built-in arguments or by a JSON filter object supplied via filter\_object/custom\_filter. Multiple filter arguments are concatenated using the AND operator, while arguments that support a comma-separated list of values use an OR operator between each value. Returned list issues if no arguments are provided.

**Required licenses**

This command is available with any Cortex XSIAM, Cortex XDR, and Cortex Cloud licenses.

<details>

<summary>Arguments</summary>

| Argument Name                                    | Description                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         | Required |
| ------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------- |
| issue\_ids                                       | A comma-separated list of unique issue IDs.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         | Optional |
| severity                                         | A comma-separated list of issue severities. Possible values are: low, medium, high, critical.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       | Optional |
| filter\_object                                   | A JSON string representing a raw filter object. If provided, this overrides all other filter arguments.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             | Optional |
| custom\_filter                                   | A custom filter. When this argument is used, the other filter arguments are not relevant.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                           | Optional |
| Identity\_types                                  | A comma-separated list of account types. Possible values are: ANONYMOUS, APPLICATION, COMPUTE, FEDERATED\_IDENTITY, SERVICE, SERVICE\_ACCOUNT, TEMPORARY\_CREDENTIALS, TOKEN, UNKNOWN, USER.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        | Optional |
| agent\_ids                                       | A comma-separated list of unique agent identifiers.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 | Optional |
| action\_external\_hostnames                      | A comma-separated list of hostnames to connect to.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  | Optional |
| rule\_ids                                        | A comma-separated list of user rule identifiers.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    | Optional |
| rule\_names                                      | A comma-separated list of user rule names.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          | Optional |
| issue\_names                                     | A comma-separated list of issue names.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              | Optional |
| issue\_sources                                   | A comma-separated list of issue sources. Possible values are: AI Security Posture, API Posture Scanner, API Traffic Monitor, ASM, Agentless Disk Scanner, Attack Path, Attack Surface Test, CAS CVE Scanner, CAS License Scanner, CAS Secret Scanner, CI/CD Risks, CIEM Scanner, CLI Scanner, CSPM Scanner, Cloud Network Analyzer, Compute Policy, Correlation, Custom Alert, Data Policy, Health, IaC Scanner, IoT Security, Kubernetes Scanner, PAN NGFW, Package Operational Risk, Prisma Cloud, Prisma Cloud Compute, SAST Scanner, SaaS Attachments, Secrets Scanner, Threat Intelligence, Vulnerability Policy, XDR Agent, XDR Analytics, XDR Analytics BIOC, XDR BIOC, XDR IOC, XDR Managed Threat Hunting. | Optional |
| issue\_action\_status                            | The issue action status.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            | Optional |
| action\_local\_ports                             | A comma-separated list of local ports for the connection.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                           | Optional |
| action\_remote\_ports                            | A comma-separated list of remote ports for the connection.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          | Optional |
| dst\_action\_external\_hostnames                 | A comma-separated list of destination hostnames to connect to.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      | Optional |
| sort\_field                                      | The field by which to sort the results. Default is source\_insert\_ts.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              | Optional |
| sort\_order                                      | The order in which to sort the results. Possible values are: DESC, ASC. Default is DESC.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            | Optional |
| page                                             | The page number of issues to return for pagination. Default is 0.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   | Optional |
| page\_size                                       | The number of issues to return per page. Default is 50.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             | Optional |
| start\_time                                      | The start time to filter by. Supports an epoch timestamp or the simplified extended ISO format (YYYY-MM-DDThh:flag\_mm:ss).                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         | Optional |
| end\_time                                        | The end time to filter by. Supports an epoch timestamp or the simplified extended ISO format (YYYY-MM-DDThh:flag\_mm:ss).                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                           | Optional |
| starred                                          | Whether the issue is starred. Possible values are: true, false.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     | Optional |
| mitre\_technique\_id\_and\_names                 | A comma-separated list of MITRE attack techniques.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  | Optional |
| issue\_categories                                | A comma-separated list of issue categories.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         | Optional |
| issue\_domains                                   | A comma-separated list of issue domains. Possible values are: Health, Hunting, IT, Posture, Security.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               | Optional |
| issue\_descriptions                              | A comma-separated list of issue descriptions.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       | Optional |
| os\_actor\_process\_image\_sha256                | A comma-separated list of SHA256 hashes of the OS actor process image.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              | Optional |
| action\_file\_macro\_sha256                      | A comma-separated list of SHA256 hashes of the action file macro.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   | Optional |
| status                                           | A comma-separated list of status progress values. Possible values are: New, In Progress, Resolved.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  | Optional |
| not\_status                                      | A comma-separated list of status progress values to exclude. Possible values are: New, In Progress, Resolved.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       | Optional |
| asset\_ids                                       | A comma-separated list of asset IDs related to the issue.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                           | Optional |
| assignees                                        | A comma-separated list of either assignee emails or names, not both. Use "unassigned" for unassigned issues or "assigned" for all assigned issues.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  | Optional |
| output\_keys                                     | A comma-separated list of outputs to include in the context.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        | Optional |
| user\_names                                      | A comma-separated list of names assigned to the user ID during agent runtime.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       | Optional |
| actor\_process\_image\_names                     | A comma-separated list of binary file names.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        | Optional |
| causality\_actor\_process\_image\_command\_lines | A comma-separated list of causality graph object command lines.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     | Optional |
| actor\_process\_image\_command\_line             | The command line used by the process image initiated by the causality actor.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        | Optional |
| action\_process\_image\_command\_lines           | A comma-separated list of command lines of the created process.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     | Optional |
| actor\_process\_image\_sha256                    | A comma-separated list of SHA256 hashes of the binary file.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         | Optional |
| causality\_actor\_process\_image\_sha256         | A comma-separated list of SHA256 hashes of the binary file.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         | Optional |
| action\_process\_image\_sha256                   | A comma-separated list of SHA256 hashes of the binary file.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         | Optional |
| action\_file\_image\_sha256                      | A comma-separated list of SHA256 hashes of the file related to the event.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                           | Optional |
| action\_registry\_names                          | A comma-separated list of registry names.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                           | Optional |
| action\_registry\_key\_data                      | A comma-separated list of registry key data values.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 | Optional |
| host\_ips                                        | A comma-separated list of host IP addresses.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        | Optional |
| action\_local\_ips                               | A comma-separated list of local IP addresses for the connection.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    | Optional |
| action\_remote\_ips                              | A comma-separated list of remote IP addresses for the connection.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   | Optional |

</details>

<details>

<summary>Outputs</summary>

**Core.Issue.internal\_id** _string_

The unique ID of the issue.

**Core.Issue.source\_insert\_ts** _number_

The detection timestamp.

**Core.Issue.issue\_name** _string_

The name of the issue.

**Core.Issue.severity** _string_

The severity of the issue.

**Core.Issue.status** _string_

The status of the issue.

**Core.Issue.issue\_category** _string_

The category of the issue.

**Core.Issue.issue\_action\_status\_readable** _string_

The issue action status in readable format.

**Core.Issue.issue\_description** _string_

The issue description.

**Core.Issue.agent\_ip\_addresses** _string_

The host IP address.

**Core.Issue.agent\_hostname** _string_

The hostname.

**Core.Issue.Identity\_type** _string_

The identity type of the account.

**Core.Issue.agent\_id** _string_

The agent (endpoint) ID associated with the issue.

**Core.Issue.asset\_ids** _string_

The asset IDs related to the issue.

**Core.Issue.issue\_domain** _string_

The domain of the issue.

**Core.Issue.case\_ids** _number_

The case IDs associated with the issue.

**Core.Issue.issue\_source** _string_

The source of the issue.

**Core.Issue.starred** _boolean_

Whether the issue is starred.

**Core.Issue.assigned\_to\_pretty** _string_

The pretty name of the user assigned to the issue.

**Core.Issue.assigned\_to** _string_

The user assigned to the issue.

**Core.Issue.mitre\_tactic\_id\_and\_name** _string_

The MITRE attack tactic.

**Core.Issue.mitre\_technique\_id\_and\_name** _string_

The MITRE attack technique.

**Core.Issue.issue\_action\_status** _string_

The issue action status.

**Core.Issue.action\_file\_macro\_sha256** _string_

File Macro SHA256 hash of the action file macro.

**Core.Issue.action\_process\_image\_sha256** _string_

Action process image SHA256 hash.

**Core.Issue.causality\_actor\_process\_image\_sha256** _string_

Causality actor process image SHA256 hash.

**Core.Issue.os\_actor\_process\_image\_sha256** _string_

OS Parent SHA256 hash of the OS actor process image.

**Core.Issue.actor\_process\_image\_sha256** _string_

Actor process image SHA256 hash.

**Core.IssueMetadata.returned\_count** _number_

The actual number of issues that match all filter criteria and returned in this specific response.

**Core.IssueMetadata.filtered\_count** _number_

The total number of issues in the system that match all filter criteria.

</details>

### updateIssue

***

Updates the properties of an issue. This command does not provide an explicit indication of success.

**Required licenses**

This command is available with any Cortex XSIAM, Cortex XDR, and Cortex Cloud licenses.

<details>

<summary>Arguments</summary>

| Argument Name        | Description                                                                                                                                                                                                                                                                                     | Required |
| -------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------- |
| id                   | Issue ID to update.                                                                                                                                                                                                                                                                             | Required |
| assigned\_user\_mail | Email address of the user to assign the issue to.                                                                                                                                                                                                                                               | Optional |
| severity             | Change the severity of an issue. Possible values are: low, medium, high, critical.                                                                                                                                                                                                              | Optional |
| name                 | Change the issue name.                                                                                                                                                                                                                                                                          | Optional |
| occurred             | Change the occurred time of an issue. Supports different time formats, for example: 3 days ago, 2017-09-27T10:00:00+03:00.                                                                                                                                                                      | Optional |
| phase                | Change the phase of an issue. Possible values are: Triage, Investigation, Containment, Response.                                                                                                                                                                                                | Optional |
| type                 | Change the type of an issue.                                                                                                                                                                                                                                                                    | Optional |
| description          | Change the description of an issue.                                                                                                                                                                                                                                                             | Optional |
| status               | Change the status of an issue. Possible values are: New, In Progress, Resolved - Known Issue, Resolved - Duplicate Issue, Resolved - False Positive, Resolved - other, Resolved - True Positive, Resolved - Security Testing, Resolved - Dismissed, Resolved - Fixed, Resolved - Risk Accepted. | Optional |
| link\_cases          | A comma-separated list of case IDs to link the issue to.                                                                                                                                                                                                                                        | Optional |
| unlink\_cases        | A comma-separated list of case IDs to unlink the issue from.                                                                                                                                                                                                                                    | Optional |

</details>

There are no outputs for this command.

### getIssueRecommendations

***

Returns comprehensive recommendations for one or more issues, including remediation steps, playbook suggestions, and recommended quick actions.

**Required licenses**

This command is available with any Cortex XSIAM, Cortex XDR, and Cortex Cloud licenses.

<details>

<summary>Arguments</summary>

| Argument Name | Description                                                                              | Required |
| ------------- | ---------------------------------------------------------------------------------------- | -------- |
| issue\_ids    | A comma-separated list of issue IDs to get recommendations for (maximum 10 per request). | Required |

</details>

<details>

<summary>Outputs</summary>

**Core.IssueRecommendations.IssueID** _string_

The unique identifier of the issue.

**Core.IssueRecommendations.IssueName** _string_

The name of the issue.

**Core.IssueRecommendations.Severity** _string_

The severity of the issue.

**Core.IssueRecommendations.Description** _string_

The description of the issue.

**Core.IssueRecommendations.Remediation** _unknown_

The remediation steps for the issue, or a list of remediation techniques.

**Core.IssueRecommendations.NetworkReachability** _unknown_

The network reachability information for the issue.

**Core.IssueRecommendations.PlaybookSuggestions.PlaybookID** _string_

The ID of the suggested playbook.

**Core.IssueRecommendations.PlaybookSuggestions.SuggestionRuleID** _string_

The ID of the suggestion rule.

**Core.IssueRecommendations.PlaybookSuggestions.Name** _string_

The name of the suggested playbook.

**Core.IssueRecommendations.PlaybookSuggestions.Comment** _string_

A comment about the suggested playbook.

**Core.IssueRecommendations.QuickActionSuggestions.Name** _string_

The name of the suggested quick action.

**Core.IssueRecommendations.QuickActionSuggestions.SuggestionRuleID** _string_

The ID of the suggestion rule.

**Core.IssueRecommendations.QuickActionSuggestions.Brand** _string_

The brand of the suggested quick action.

**Core.IssueRecommendations.QuickActionSuggestions.Category** _string_

The category of the suggested quick action.

**Core.IssueRecommendations.QuickActionSuggestions.Description** _string_

The description of the suggested quick action.

**Core.IssueRecommendations.QuickActionSuggestions.PrettyName** _string_

The display name of the suggested quick action.

**Core.IssueRecommendations.QuickActionSuggestions.Arguments.Name** _string_

Name

**Core.IssueRecommendations.QuickActionSuggestions.Arguments.PrettyName** _string_

PrettyName

**Core.IssueRecommendations.QuickActionSuggestions.Arguments.PrettyPredefined** _string_

PrettyPredefined

**Core.IssueRecommendations.QuickActionSuggestions.Arguments.Description** _string_

Description

**Core.IssueRecommendations.QuickActionSuggestions.Arguments.Required** _unknown_

Required

**Core.IssueRecommendations.ExistingCodeBlock** _string_

The existing code block (AppSec issues only).

**Core.IssueRecommendations.SuggestedCodeBlock** _string_

The suggested code block (AppSec issues only).

</details>

### getRawAlerts

***

Returns the full original alert data that caused the creation of the specified issues.

**Required licenses**

This command is available with any Cortex XSIAM, Cortex XDR, and Cortex Cloud licenses.

<details>

<summary>Arguments</summary>

| Argument Name                 | Description                                                                                                                                                                                                   | Required |
| ----------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------- |
| issue\_ids                    | A comma-separated list of issue IDs to retrieve the original alerts for.                                                                                                                                      | Required |
| events\_from\_decider\_format | Whether to return the events\_from\_decider context output as a dictionary (the raw API response) or as a list (improved for playbook automation). Possible values are: list, dict. Default is dict.          | Optional |
| dynamic\_analysis             | Whether to additionally return the dynamic analysis of each issue under Core.DynamicAnalysis, alongside the original alert data under Core.OriginalAlert. Possible values are: true, false. Default is false. | Optional |

</details>

<details>

<summary>Outputs</summary>

**Core.OriginalAlert.internal\_id** _unknown_

The internal ID of the alert.<br>

</details>

### getHealthIssues

***

Returns a list of tenant health issues based on the provided filter criteria.

**Required licenses**

This command is available with any Cortex XSIAM, Cortex XDR, and Cortex Cloud licenses.<br>

<details>

<summary>Arguments</summary>

| Argument Name  | Description                                                                                                                                                                                                                            | Required |
| -------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------- |
| severity       | A comma-separated list of severity levels to filter by. Possible values are: info, low, medium, high, critical, unknown.                                                                                                               | Optional |
| type           | A comma-separated list of issue types to filter by. Possible values are: Ingestion, Collection, Parsing, Event Forwarding, Correlation, Permissions, Discovery, Registry, Agentless Disk Scanning, Data Security Scanning, Automation. | Optional |
| time\_frame    | Returns health issues whose insert timestamp is greater than or equal to this value. Accepts a relative value (e.g. "7 days ago"), an absolute ISO date (e.g. "2024-01-01T00:00:00Z"), or epoch milliseconds. Default is 7 days ago.   | Optional |
| filter\_object | A JSON string representing a raw filter object. If provided, this overrides all other filter arguments.                                                                                                                                | Optional |
| limit          | The maximum number of health issues to return. Default is 50.                                                                                                                                                                          | Optional |
| page\_size     | The number of health issues to return per page. When set, manual pagination is used and limit is ignored.                                                                                                                              | Optional |
| page           | The page number to return, starting from zero. When set, manual pagination is used and limit is ignored.                                                                                                                               | Optional |

</details>

<details>

<summary>Outputs</summary>

**Core.HealthIssue.issue\_name** _string_

The name of the health issue.

**Core.HealthIssue.timestamp** _number_

The time the health issue was inserted (epoch milliseconds).

</details>
