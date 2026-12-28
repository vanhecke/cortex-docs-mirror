---
tags:
  - cortex-xsiam
  - cortex-xdr
  - cortex-cloud
  - cortex-cloud-runtime
  - cortex-cloud-posture
  - cortex-agentix
---

# AppSec commands

* [getAppSecIssues](#getappsecissues)
* [appsecRemediateIssue](#appsecremediateissue)

### **getAppSecIssues**

***

Returns a list of application-security issues based on the provided filter criteria.

**Required licenses**

This command requires one of the following licenses:

* Cortex XSIAM Premium
* Cortex XDR EP Cloud
* Cloud Runtime Security
* Cloud Posture Security

<details>

<summary>Arguments</summary>

| Argument Name               | Description                                                                                                                                                                                                                                                           | Required |
| --------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------- |
| issue\_categories           | A comma-separated list of issue categories to filter by. If not specified, all applicable issue categories are queried based on the provided filters. Possible values are: `vulnerabilities`, `secrets`, `iac`, `weaknesses`, `operational_risk`, `licenses`, `cicd`. | Optional |
| limit                       | The maximum number of issues to return. Default is `50`.                                                                                                                                                                                                              | Optional |
| all\_results                | Whether to return all results. If `true`, overrides the `limit` argument. Possible values are: `true`, `false`. Default is `false`.                                                                                                                                   | Optional |
| sort\_field                 | The order in which to sort the results. Possible values are: `DESC`, `ASC`. Default is `DESC`.                                                                                                                                                                        | Optional |
| sort\_order                 | The order in which to sort the results. Possible values are: `DESC`, `ASC`. Default is `DESC`.                                                                                                                                                                        | Optional |
| start\_time                 | The start time for filtering according to the issue insert time. Supports free-text relative and absolute times. For example: `7 days ago`, `2023-06-15T10:30:00Z`.                                                                                                   | Optional |
| end\_time                   | The end time for filtering according to the issue insert time. Supports free-text relative and absolute times. For example: `7 days ago`, `2023-06-15T10:30:00Z`.                                                                                                     | Optional |
| issue\_ids                  | A comma-separated list of issue IDs to filter by.                                                                                                                                                                                                                     | Optional |
| assignees                   | A comma-separated list of emails of the users assigned to the issue. Use `unassigned` for all unassigned issues or `assigned` for all assigned issues.                                                                                                                | Optional |
| collaborators               | A comma-separated list of collaborators of the issue.                                                                                                                                                                                                                 | Optional |
| statuses                    | A comma-separated list of issue statuses to filter by. Possible values are: `New`, `In Progress`, `Resolved`.                                                                                                                                                         | Optional |
| issue\_names                | A comma-separated list of issue names to filter by.                                                                                                                                                                                                                   | Optional |
| asset\_names                | A comma-separated list of names of the affected assets to filter by.                                                                                                                                                                                                  | Optional |
| repositories                | A comma-separated list of repositories to filter by.                                                                                                                                                                                                                  | Optional |
| file\_paths                 | A comma-separated list of file paths to filter by.                                                                                                                                                                                                                    | Optional |
| backlog\_statuses           | A comma-separated list of backlog statuses to filter by. Possible values are: `BACKLOG`, `NEW`.                                                                                                                                                                       | Optional |
| cvss\_score\_gte            | The minimum CVSS score to filter by.                                                                                                                                                                                                                                  | Optional |
| epss\_score\_gte            | The minimum EPSS score to filter by.                                                                                                                                                                                                                                  | Optional |
| has\_kev                    | Whether to filter by vulnerabilities that have a Known Exploited Vulnerability (KEV). Possible values are: `true`, `false`.                                                                                                                                           | Optional |
| severities                  | A comma-separated list of issue severities to filter by. Possible values are: `info`, `low`, `medium`, `high`, `critical`.                                                                                                                                            | Optional |
| urgencies                   | A comma-separated list of issue urgencies to filter by. Possible values are: `N/A`, `NOT_URGENT`, `URGENT`, `TOP_URGENT`.                                                                                                                                             | Optional |
| automated\_fixes\_available | A comma-separated list of automated-fix availability values to filter by. Possible values are: `true`, `false`.                                                                                                                                                       | Optional |
| slas                        | A comma-separated list of SLA statuses to filter by. Possible values are: `Approaching`, `On Track`, `Overdue`.                                                                                                                                                       | Optional |
| validations                 | A comma-separated list of validation statuses to filter by. Possible values are: `INVALID`, `NO_VALIDATION`, `PRIVILEGED`, `UNAVAILABLE`, `VALID`.                                                                                                                    | Optional |

</details>

<details>

<summary>Outputs</summary>

**Core.AppsecIssue.InternalID** _string_

The unique identifier of the issue.

**Core.AppsecIssue.AssetName** _string_

The name of the affected asset.

**Core.AppsecIssue.Severity** _string_

The severity of the issue.

**Core.AppsecIssue.EPSSScore** _number_

The EPSS score of the issue.

**Core.AppsecIssue.CVSSScore** _number_

The CVSS score of the issue.

**Core.AppsecIssue.Assignee** _string_

The user assigned to the issue.

**Core.AppsecIssue.IsFixable** _boolean_

Whether an automated fix is available for the issue.

**Core.AppsecIssue.IssueName** _string_

The name of the issue.

**Core.AppsecIssue.IssueSource** _string_

The source of the issue.

**Core.AppsecIssue.IssueCategory** _string_

The category of the issue.

**Core.AppsecIssue.IssueDomain** _string_

The domain of the issue.

**Core.AppsecIssue.IssueDescription** _string_

The description of the issue.

**Core.AppsecIssue.Status** _string_

The status of the issue.

**Core.AppsecIssue.TimeAdded** _number_

The time the issue was added.

**Core.AppsecIssue.Urgency** _string_

The urgency of the issue.

**Core.AppsecIssue.SLAStatus** _string_

The SLA status of the issue.

**Core.AppsecIssue.SecretValidation** _string_

The secret validation status of the issue.

**Core.AppsecIssue.RepositoryName** _string_

The name of the repository.

**Core.AppsecIssue.PackageVersion** _string_

The package version associated with the issue.

**Core.AppsecIssue.FixVersions** _unknown_

The versions that fix the issue.

**Core.AppsecIssue.RepositoryOrganization** _string_

The organization of the repository.

**Core.AppsecIssue.FilePath** _string_

The path of the relevant file.

**Core.AppsecIssue.Collaborator** _string_

The collaborator associated with the issue.

**Core.AppsecIssue.HasKEV** _boolean_

Whether the issue has a Known Exploited Vulnerability (KEV).

**Core.AppsecIssue.BacklogStatus** _string_

The backlog status of the issue.

**Core.AppsecIssue.RepositoryIsPublic** _boolean_

Whether the repository is public.

**appsecRemediateIssue**

</details>

***

### appsecRemediateIssue

Creates automated pull requests to remediate one or more application-security issues.

**Required licenses**

This command requires one of the following licenses with the Application Security add-on:

* Cortex XSIAM Premium
* Cortex XDR EP Cloud
* Cloud Runtime Security
* Cloud Posture Security

<details>

<summary>Arguments</summary>

| Argument Name | Description                                                                | Required |
| ------------- | -------------------------------------------------------------------------- | -------- |
| issue\_ids    | A comma-separated list of issue IDs to remediate (maximum 10 per request). | Required |
| title         | A custom title for the generated pull request.                             | Optional |

</details>

<details>

<summary>Outputs</summary>

**Core.TriggeredPRs.IssueID** _string_

The issue identifier.

**Core.TriggeredPRs.Status** _string_

The PR status: "triggered" or "automated\_fix\_not\_available".

</details>
