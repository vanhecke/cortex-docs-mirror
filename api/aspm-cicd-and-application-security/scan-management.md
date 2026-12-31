# Scan Management
Applies to: XSIAM XDR CLOUD
src: xsiam-api/aspm-cicd-and-application-security/scan-management, xdr-api/aspm-cicd-and-application-security/scan-management, cortex-cloud-api/aspm-cicd-and-application-security/scan-management

APIs for managing scans

## Get unscanned AppSec scan management repositories

[only XSIAM]

> Get a list of Application Security repositories that have not been scanned. You can optionally filter by specifying the number of days past during which the repositories were not scanned.\
> \
> \*\*Required license:\*\* Cortex XSIAM Premium. In Cortex XSIAM Enterprise and Cortex NG SIEM, requires the Cortex Cloud Posture Management add-on. Not supported in XSIAM Enterprise Plus.

[/only]

[only XDR]

> Get a list of Application Security repositories that have not been scanned. You can optionally filter by specifying the number of days past during which the repositories were not scanned.\
> \
> \*\*Required license:\*\* Cortex XDR with the Cortex Cloud Posture Management or Cortex Cloud Runtime Security with Application Security Add-on.

[/only]

[only CLOUD]

> Get a list of Application Security repositories that have not been scanned. You can optionally filter by specifying the number of days past during which the repositories were not scanned.\
> \
> \*\*Required license:\*\* Cortex Cloud Posture Management or Cortex Cloud Runtime Security, together with the Application Security add-on.

[/only]

Server: `https://api-yourfqdn`

Tag `Scan management`

**GET** `/public_api/appsec/v1/scans/unscanned-repositories` (GetUnscannedRepos)
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Query parameters: `days` (number double, default `7`): Define the time period in days previous to now
Responses:
- 200: Ok
  - (array of `BasicScanInfo`)

Schemas:
- `BasicScanInfo` (object)
  - `organizationId` (string): Organization ID
  - `repoId` (string): ID of the repository
  - `repoName` (string): Name of the repository

## Get AppSec branch periodic scans

[only XSIAM]

> Branch periodic scans are automated checks that assess the security posture of applications and infrastructure. \
> \
> Get the details of branch periodic scans.\
> \
> \*\*How to access branch periodic scans in the UI:\*\* Under \*\*Modules\*\* select \*\*Application Security\*\* > \*\*Branch Periodic Scanning\*\* (under \*\*Scans\*\*).\
> \
> \*\*Required license:\*\* Cortex XSIAM Premium. In Cortex XSIAM Enterprise and Cortex NG SIEM, requires the Cortex Cloud Posture Management add-on. Not supported in XSIAM Enterprise Plus.

[/only]

[only XDR]

> Branch periodic scans are automated checks that assess the security posture of applications and infrastructure. \
> \
> Get the details of branch periodic scans.\
> \
> \*\*How to access branch periodic scans in the UI:\*\* Under \*\*Modules\*\* select \*\*Application Security\*\* > \*\*Branch Periodic Scanning\*\* (under \*\*Scans\*\*).\
> \
> \*\*Required license:\*\* Cortex XDR with the Cortex Cloud Posture Management or Cortex Cloud Runtime Security with Application Security Add-on.

[/only]

[only CLOUD]

> Branch periodic scans are automated checks that assess the security posture of applications and infrastructure. \
> \
> Get the details of branch periodic scans.\
> \
> \*\*How to access branch periodic scans in the UI:\*\* Under \*\*Modules\*\* select \*\*Application Security\*\* > \*\*Branch Periodic Scanning\*\* (under \*\*Scans\*\*).\
> \
> \*\*Required license:\*\* Cortex Cloud Posture Management or Cortex Cloud Runtime Security, together with the Application Security add-on.

[/only]

Server: `https://api-yourfqdn`

Tag `Scan management`

**GET** `/public_api/appsec/v1/scans/periodic` (GetPeriodicScans)
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Query parameters: `organizationName` (string); `repositories` (array of string); `branchName` (string); `scanHealth` (`ScanHealthEnum`); `days` (number double, default `7`); `offset` (number double, default `0`); `limit` (number double, default `100`)
Responses:
- 200: Ok
  - (array of `PeriodicScansResponse`)

Schemas:
- `ScanHealthEnum` (string, enum: COMPLETED, ERROR, PARTIALLY_COMPLETED, IN_PROGRESS): The health of the scan. Valid values include: - `ERROR`: Indicates an error with the scan - `PARTIALLY_COMPLETED`: Indicates that the scan executed partially with some scan modules succeeded and others failing - `IN_PROGRESS`: The scan is in progress - `COMPLETED`: Indicates that the scan is complete
  - (string, enum: COMPLETED, ERROR, PARTIALLY_COMPLETED, IN_PROGRESS): The health of the scan. Valid values include: - `ERROR`: Indicates an error with the scan - `PARTIALLY_COMPLETED`: Indicates that the scan executed partially with some scan modules succeeded and others failing - `IN_PROGRESS`: The scan is in progress - `COMPLETED`: Indicates that the scan is complete
- `PeriodicScansResponse` (object)
  - `branchName` (string): The branch analyzed during the scan
  - `findingsSeverityBreakdown` (`Record_string.number_`)
  - `findingsTypesBreakdown` (`Record_string.number_`)
  - `integrationId` (string)
  - `issuesFound` (`Record_string.number_`)
  - `issuesTypesBreakdown` (`Record_string.number_`)
  - `organizationName` (string): The organization owning the repository
  - `provider` (string)
  - `repoName` (string): Name of the scanned repository
  - `repositoryId` (string): ID of the scanned repository
  - `scanDate` (string): Timestamp of the last scan execution
  - `scanHealth` (`ScanHealthEnum`)
  - `scanId` (string): Scan ID
- `Record_string.number_` (object)
  - (any key: number double)

## Get AppSec Pull Request scans

[only XSIAM]

> Pull Request (PR) scans are initiated by events triggered by version control systems such as GitHub, GitLab, Bitbucket and Azure Repos, or via webhooks. These scans are run on default or non-default branches containing open PRs or Merge Requests (MR) from your integrated repositories.\
> \
> Get the details of PR scans.\
> \
> \*\*How to access Pull Request scans in the UI:\*\* Under \*\*Modules\*\* select \*\*Application Security\*\* \*\*Pull Request Scans\*\* (under \*\*Scans\*\*).\
> \
> \*\*Required license:\*\* Cortex XSIAM Premium. In Cortex XSIAM Enterprise and Cortex NG SIEM, requires the Cortex Cloud Posture Management add-on. Not supported in XSIAM Enterprise Plus.

[/only]

[only XDR]

> Pull Request (PR) scans are initiated by events triggered by version control systems such as GitHub, GitLab, Bitbucket and Azure Repos, or via webhooks. These scans are run on default or non-default branches containing open PRs or Merge Requests (MR) from your integrated repositories.\
> \
> Get the details of PR scans.\
> \
> \*\*How to access Pull Request scans in the UI:\*\* Under \*\*Modules\*\* select \*\*Application Security\*\* \*\*Pull Request Scans\*\* (under \*\*Scans\*\*).\
> \
> \*\*Required license:\*\* Cortex XDR with the Cortex Cloud Posture Management or Cortex Cloud Runtime Security with Application Security Add-on.

[/only]

[only CLOUD]

> Pull Request (PR) scans are initiated by events triggered by version control systems such as GitHub, GitLab, Bitbucket and Azure Repos, or via webhooks. These scans are run on default or non-default branches containing open PRs or Merge Requests (MR) from your integrated repositories.\
> \
> Get the details of PR scans.\
> \
> \*\*How to access Pull Request scans in the UI:\*\* Under \*\*Modules\*\* select \*\*Application Security\*\* \*\*Pull Request Scans\*\* (under \*\*Scans\*\*).\
> \
> \*\*Required license:\*\* Cortex Cloud Posture Management or Cortex Cloud Runtime Security, together with the Application Security add-on.

[/only]

Server: `https://api-yourfqdn`

Tag `Scan management`

**GET** `/public_api/appsec/v1/scans/pr` (GetPRScans)
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Query parameters: `organizationName` (string); `repositories` (array of string); `branchName` (string); `prId` (string); `prTitle` (string); `prStatus` (`ScanStatus`); `scanHealth` (`ScanHealthEnum`); `days` (number double, default `7`); `offset` (number double, default `0`); `limit` (number double, default `100`)
Responses:
- 200: Ok
  - (array of `PRScansResponse`)

Schemas:
- `ScanStatus` (string, enum: ERROR, FAILED, IN_PROGRESS, PASSED, PASSED_WITH_ISSUES): Status of the PR scan. Valid values include: - `PASSED` - `PASSED_WITH_ISSUES` - `BLOCKED` - `IN_PROGRESS` - `ERROR` - `FAILED`
  - (string, enum: ERROR, FAILED, IN_PROGRESS, PASSED, PASSED_WITH_ISSUES): Status of the PR scan. Valid values include: - `PASSED` - `PASSED_WITH_ISSUES` - `BLOCKED` - `IN_PROGRESS` - `ERROR` - `FAILED`
- `ScanHealthEnum` (string, enum: COMPLETED, ERROR, PARTIALLY_COMPLETED, IN_PROGRESS): The health of the scan. Valid values include: - `ERROR`: Indicates an error with the scan - `PARTIALLY_COMPLETED`: Indicates that the scan executed partially with some scan modules succeeded and others failing - `IN_PROGRESS`: The scan is in progress - `COMPLETED`: Indicates that the scan is complete
  - (string, enum: COMPLETED, ERROR, PARTIALLY_COMPLETED, IN_PROGRESS): The health of the scan. Valid values include: - `ERROR`: Indicates an error with the scan - `PARTIALLY_COMPLETED`: Indicates that the scan executed partially with some scan modules succeeded and others failing - `IN_PROGRESS`: The scan is in progress - `COMPLETED`: Indicates that the scan is complete
- `PRScansResponse` (object)
  - `blockingPolicyId` (string)
  - `blockingPolicyName` (string)
  - `branchName` (string): Name of the branch analyzed during the scan
  - `commitId` (string): The commit included in the PR
  - `findingsSeverityBreakdown` (`Record_string.number_`)
  - `findingsTypesBreakdown` (`Record_string.number_`)
  - `integrationId` (string)
  - `issuesFound` (`Record_string.number_`)
  - `issuesTypesBreakdown` (`Record_string.number_`)
  - `organizationName` (string): Specifies the organization owning the repository
  - `provider` (string)
  - `pullRequestId` (string): The ID of the PR
  - `pullRequestStatus` (`ScanStatus`)
  - `pullRequestTitle` (string)
  - `repoName` (string)
  - `repositoryId` (string): ID of the scanned repository
  - `scanDate` (string): The timestamp of the last scan execution
  - `scanHealth` (`ScanHealthEnum`)
  - `scanId` (string)
  - `userEmail` (string)
- `Record_string.number_` (object)
  - (any key: number double)

## Get AppSec CI scans

[only XSIAM]

> CI scans detect exposed secrets, misconfigurations in your infrastructure-as-code (IaC) files, vulnerabilities in your software composition analysis (SCA) packages, and license non-compliance in your CI pipelines.\
> \
> Get the details of CI scans.\
> \
> \*\*How to access CI scans in the UI:\*\* Under \*\*Modules\*\* select \*\*Application Security\*\* > \*\*CI Scans\*\* (under \*\*Scans\*\*).\
> \
> \*\*Required license:\*\* Cortex XSIAM Premium. In Cortex XSIAM Enterprise and Cortex NG SIEM, requires the Cortex Cloud Posture Management add-on. Not supported in XSIAM Enterprise Plus.

[/only]

[only XDR]

> CI scans detect exposed secrets, misconfigurations in your infrastructure-as-code (IaC) files, vulnerabilities in your software composition analysis (SCA) packages, and license non-compliance in your CI pipelines.\
> \
> Get the details of CI scans.\
> \
> \*\*How to access CI scans in the UI:\*\* Under \*\*Modules\*\* select \*\*Application Security\*\* > \*\*CI Scans\*\* (under \*\*Scans\*\*).\
> \
> \*\*Required license:\*\* Cortex XDR with the Cortex Cloud Posture Management or Cortex Cloud Runtime Security with Application Security Add-on.

[/only]

[only CLOUD]

> CI scans detect exposed secrets, misconfigurations in your infrastructure-as-code (IaC) files, vulnerabilities in your software composition analysis (SCA) packages, and license non-compliance in your CI pipelines.\
> \
> Get the details of CI scans.\
> \
> \*\*How to access CI scans in the UI:\*\* Under \*\*Modules\*\* select \*\*Application Security\*\* > \*\*CI Scans\*\* (under \*\*Scans\*\*).\
> \
> \*\*Required license:\*\* Cortex Cloud Posture Management or Cortex Cloud Runtime Security, together with the Application Security add-on.

[/only]

Server: `https://api-yourfqdn`

Tag `Scan management`

**GET** `/public_api/appsec/v1/scans/ci` (GetCIScans)
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Query parameters: `organizationName` (string); `repositories` (array of string); `ciStatus` (`ScanStatus`); `scanHealth` (`ScanHealthEnum`); `days` (number double, default `7`); `offset` (number double, default `0`); `limit` (number double, default `100`)
Responses:
- 200: Ok
  - (array of `CIScansResponse`)

Schemas:
- `ScanStatus` (string, enum: ERROR, FAILED, IN_PROGRESS, PASSED, PASSED_WITH_ISSUES): Status of the PR scan. Valid values include: - `PASSED` - `PASSED_WITH_ISSUES` - `BLOCKED` - `IN_PROGRESS` - `ERROR` - `FAILED`
  - (string, enum: ERROR, FAILED, IN_PROGRESS, PASSED, PASSED_WITH_ISSUES): Status of the PR scan. Valid values include: - `PASSED` - `PASSED_WITH_ISSUES` - `BLOCKED` - `IN_PROGRESS` - `ERROR` - `FAILED`
- `ScanHealthEnum` (string, enum: COMPLETED, ERROR, PARTIALLY_COMPLETED, IN_PROGRESS): The health of the scan. Valid values include: - `ERROR`: Indicates an error with the scan - `PARTIALLY_COMPLETED`: Indicates that the scan executed partially with some scan modules succeeded and others failing - `IN_PROGRESS`: The scan is in progress - `COMPLETED`: Indicates that the scan is complete
  - (string, enum: COMPLETED, ERROR, PARTIALLY_COMPLETED, IN_PROGRESS): The health of the scan. Valid values include: - `ERROR`: Indicates an error with the scan - `PARTIALLY_COMPLETED`: Indicates that the scan executed partially with some scan modules succeeded and others failing - `IN_PROGRESS`: The scan is in progress - `COMPLETED`: Indicates that the scan is complete
- `CIScansResponse` (object)
  - `blockingPolicyId` (string)
  - `blockingPolicyName` (string)
  - `branchName` (string): The name of the branch analyzed during the scan
  - `ciStatus` (`ScanStatus`)
  - `findingsSeverityBreakdown` (`Record_string.number_`)
  - `findingsTypesBreakdown` (`Record_string.number_`)
  - `integrationId` (string)
  - `issuesFound` (`Record_string.number_`)
  - `issuesTypesBreakdown` (`Record_string.number_`)
  - `organizationName` (string): Name of the organization owning the repository
  - `provider` (string)
  - `repoName` (string): Name of the scanned repository
  - `repositoryId` (string): ID of the scanned repository
  - `scanDate` (string): The timestamp of the last scan execution
  - `scanHealth` (`ScanHealthEnum`)
  - `scanId` (string)
- `Record_string.number_` (object)
  - (any key: number double)

## List AppSec scan issues

[only XSIAM]

> Get a list of the issues discovered in the scan specified by scan ID.\
> \
> \*\*Required license:\*\* Cortex XSIAM Premium. In Cortex XSIAM Enterprise and Cortex NG SIEM, requires the Cortex Cloud Posture Management add-on. Not supported in XSIAM Enterprise Plus.

[/only]

[only XDR]

> Get a list of the issues discovered in the scan specified by scan ID.\
> \
> \*\*Required license:\*\* Cortex XDR with the Cortex Cloud Posture Management or Cortex Cloud Runtime Security with Application Security Add-on.

[/only]

[only CLOUD]

> Get a list of the issues discovered in the scan specified by scan ID.\
> \
> \*\*Required license:\*\* Cortex Cloud Posture Management or Cortex Cloud Runtime Security, together with the Application Security add-on.

[/only]

Server: `https://api-yourfqdn`

Tag `Scan management`

**GET** `/public_api/appsec/v1/scans/{scanId}/issues` (GetScanIssues)
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Path parameters: `scanId` (string, required)
Query parameters: `severity` (`SeverityEnum`); `offset` (number double, default `0`); `limit` (number double, default `100`)
Responses:
- 200: Ok
  - (array of `ScanIssuesResponse`)

Schemas:
- `SeverityEnum` (string, enum: Critical, High, Medium, Low)
  - (string, enum: Critical, High, Medium, Low)
- `ScanIssuesResponse` (object)
  - `alert_name` (string, required)
  - `asset_name` (string, required)
  - `assignee` (string, required)
  - `branch` (string, required)
  - `created` (string, required)
  - `detection_method` (`DetectionMethod`, required)
  - `file_path` (string, required)
  - `issue_id` (string, required)
  - `pull_request_id` (string, required)
  - `repo_id` (string, required)
  - `resolution_comment` (string, required)
  - `resolution_reason` (`ResolutionReason`, required)
  - `resolution_status` (`ResolutionStatus`, required)
  - `run_id` (string, required)
  - `scan_id` (string, required)
  - `severity` (`SeverityEnum`, required)
- `DetectionMethod` (string, enum: Secrets Security, Attack Path, Cve Security, Operational Risk Security, License Security, IaC Security, CIEM Scanner, API Traffic Monitor, API Posture Scanner, CLI Scanner, Agentless Disk Scanner, Kubernetes Scanner, Compute Policy, CSPM Scanner)
  - (string, enum: Secrets Security, Attack Path, Cve Security, Operational Risk Security, License Security, IaC Security, CIEM Scanner, API Traffic Monitor, API Posture Scanner, CLI Scanner, Agentless Disk Scanner, Kubernetes Scanner, Compute Policy, CSPM Scanner)
- `ResolutionReason` (string, enum: Resolved - Known Issue, Resolved - Duplicate Incident, Resolved - False Positive, Resolved - Other, Resolved - True Positive, Resolved - Security Testing, Resolved - Dismissed, Resolved - Fixed, Resolved - Auto Resolve, Resolved - Threat Handled)
  - (string, enum: Resolved - Known Issue, Resolved - Duplicate Incident, Resolved - False Positive, Resolved - Other, Resolved - True Positive, Resolved - Security Testing, Resolved - Dismissed, Resolved - Fixed, Resolved - Auto Resolve, Resolved - Threat Handled)
- `ResolutionStatus` (string, enum: New, Under Investigation, Resolved)
  - (string, enum: New, Under Investigation, Resolved)

## List AppSec scan findings

[only XSIAM]

> Get a list of the findings discovered in the scan specified by scan ID.\
> \
> \*\*Required license:\*\* Cortex XSIAM Premium. In Cortex XSIAM Enterprise and Cortex NG SIEM, requires the Cortex Cloud Posture Management add-on. Not supported in XSIAM Enterprise Plus.

[/only]

[only XDR]

> Get a list of the findings discovered in the scan specified by scan ID.\
> \
> \*\*Required license:\*\* Cortex XDR with the Cortex Cloud Posture Management or Cortex Cloud Runtime Security with Application Security Add-on.

[/only]

[only CLOUD]

> Get a list of the findings discovered in the scan specified by scan ID.\
> \
> \*\*Required license:\*\* Cortex Cloud Posture Management or Cortex Cloud Runtime Security, together with the Application Security add-on.

[/only]

Server: `https://api-yourfqdn`

Tag `Scan management`

**GET** `/public_api/appsec/v1/scans/{scanId}/findings` (GetScanFindings)
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Path parameters: `scanId` (string, required)
Query parameters: `severity` (`SeverityEnum`); `offset` (number double, default `0`); `limit` (number double, default `100`)
Responses:
- 200: Ok
  - (array of `ScanFindingsResponse`)

Schemas:
- `SeverityEnum` (string, enum: Critical, High, Medium, Low)
  - (string, enum: Critical, High, Medium, Low)
- `ScanFindingsResponse` (object)
  - `asset_id` (string, required)
  - `asset_name` (string, required)
  - `branch` (string, required)
  - `category` (string, required)
  - `data_source` (`DataSource`, required)
  - `description` (string, required)
  - `detection_method` (`DetectionMethod`, required)
  - `file_path` (string, required)
  - `first_hash` (string, required)
  - `first_hash_time` (string, required)
  - `first_observed` (string, required)
  - `git_user` (string, required)
  - `issue_name` (string, required)
  - `last_observed` (string, required)
  - `name` (string, required)
  - `platform_id` (string, required)
  - `scan_id` (string, required)
  - `scan_source` (`ScanType`, required)
  - `severity` (`SeverityEnum`, required)
  - `suppression_type` (`SuppressionType`, required)
- `DataSource` (string, enum: GitHub, GitLab, Bitbucket, Azure Repos, Bitbucket Server, Bitbucket DataCenter, GitLab Dedicated, GitHub Enterprise, GitLab Self-Managed, Aws Code Commit)
  - (string, enum: GitHub, GitLab, Bitbucket, Azure Repos, Bitbucket Server, Bitbucket DataCenter, GitLab Dedicated, GitHub Enterprise, GitLab Self-Managed, Aws Code Commit)
- `DetectionMethod` (string, enum: Secrets Security, Attack Path, Cve Security, Operational Risk Security, License Security, IaC Security, CIEM Scanner, API Traffic Monitor, API Posture Scanner, CLI Scanner, Agentless Disk Scanner, Kubernetes Scanner, Compute Policy, CSPM Scanner)
  - (string, enum: Secrets Security, Attack Path, Cve Security, Operational Risk Security, License Security, IaC Security, CIEM Scanner, API Traffic Monitor, API Posture Scanner, CLI Scanner, Agentless Disk Scanner, Kubernetes Scanner, Compute Policy, CSPM Scanner)
- `ScanType` (string, enum: pr, cicd, periodic)
  - (string, enum: pr, cicd, periodic)
- `SuppressionType` (string, enum: Inline)
  - (string, enum: Inline)

## Rerun a repository scan

[only XSIAM]

> Create a repository scan by specifying the branch name.\
> \
> \*\*Required license:\*\* Cortex XSIAM Premium. In Cortex XSIAM Enterprise and Cortex NG SIEM, requires the Cortex Cloud Posture Management add-on. Not supported in XSIAM Enterprise Plus.

[/only]

[only XDR]

> Create a repository scan by specifying the branch name.\
> \
> \*\*Required license:\*\* Cortex XDR with the Cortex Cloud Posture Management or Cortex Cloud Runtime Security with Application Security Add-on.

[/only]

[only CLOUD]

> Create a repository scan by specifying the branch name.\
> \
> \*\*Required license:\*\* Cortex Cloud Posture Management or Cortex Cloud Runtime Security, together with the Application Security add-on.

[/only]

Server: `https://api-yourfqdn`

Tag `Scan management`

**POST** `/public_api/appsec/v1/scan/repository/{repositoryId}` (ScanRepository)
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Path parameters: `repositoryId` (string, required)
Query parameters: `scanFullGitHistory` (boolean)
Request body (application/json, required):
- `PublicScanRepositoryInput`
Responses:
- 200: Ok
  - anyOf:
    - `ScanRepositorySuccessResponse`
    - `ScanFailureResponse`

Schemas:
- `PublicScanRepositoryInput` (object)
  - `branchName` (string)
- `ScanRepositorySuccessResponse` (object)
  - `metadata` (object, required)
    - `scan_id` (string, required)
- `ScanFailureResponse` (object)
  - `err_msg` (string, required)
  - `metadata` (object, required)
    - (any key: )
    - (any key: )
