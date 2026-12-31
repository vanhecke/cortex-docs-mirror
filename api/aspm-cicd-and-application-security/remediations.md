# Remediations
Applies to: XSIAM XDR CLOUD
src: xsiam-api/aspm-cicd-and-application-security/remediations, xdr-api/aspm-cicd-and-application-security/remediations, cortex-cloud-api/aspm-cicd-and-application-security/remediations

APIs for managing Remediation

## Get Fix Suggestion

[only XSIAM]

> Retrieves a comprehensive fix suggestion for a specified application security issue. Use optional query parameters to include data such as the original code block, remediation instructions, or the suggested code fix.\
> \
> \> #### Required license:\
> \>\
> \> Cortex XSIAM Premium. In Cortex XSIAM Enterprise and Cortex NG SIEM, requires the Cortex Cloud Posture Management add-on. Not supported in XSIAM Enterprise Plus.

[/only]

[only XDR]

> Retrieves a comprehensive fix suggestion for a specified application security issue. Use optional query parameters to include data such as the original code block, remediation instructions, or the suggested code fix.\
> \
> \> #### Required license:\
> \>\
> \> Cortex XDR with the Cortex Cloud Posture Management or Cortex Cloud Runtime Security with Application Security Add-on.

[/only]

[only CLOUD]

> Retrieves a comprehensive fix suggestion for a specified application security issue. Use optional query parameters to include data such as the original code block, remediation instructions, or the suggested code fix.\
> \
> \> #### Required license:\
> \>\
> \> Cortex Cloud Posture Management or Cortex Cloud Runtime Security, together with the Application Security add-on.

[/only]

Server: `https://api-yourfqdn`

Tag `Remediations`

**GET** `/public_api/appsec/v1/issues/fix/{issueId}/fix_suggestion` (GetFixSuggestion)
Path parameters: `issueId` (string, required): The unique identifier for the specific application security issue.
Query parameters: `showCodeBlock` (boolean, default `true`): Specifies whether to include the original code block in the response.; `showRemediationInstruction` (boolean, default `false`): Specifies whether to include manual remediation instructions in the response.; `showSuggestedCodeBlock` (boolean, default `true`): Specifies whether to include the automated code fix in the response.
Responses:
- 200: Fix Suggestion Response
  - `GetIssueFixSuggestionResponse`

Schemas:
- `GetIssueFixSuggestionResponse` (object)
  - `existingCodeBlock` (string): Original vulnerable code.
  - `issueId` (string, required): Unique identifier for the issue.
  - `issueName` (string, required): Name of the security issue.
  - `remediationInstruction` (string): Manual remediation instructions.
  - `suggestedCodeBlock` (string): Automated fix suggestions.

## Trigger Fix Pull Request

[only XSIAM]

> Create automated pull requests to fix multiple security issues in a single bulk operation.\
> \
> \> #### Required license:\
> \>\
> \> Cortex XSIAM Premium. In Cortex XSIAM Enterprise and Cortex NG SIEM, requires the Cortex Cloud Posture Management add-on. Not supported in XSIAM Enterprise Plus.

[/only]

[only XDR]

> Create automated pull requests to fix multiple security issues in a single bulk operation.\
> \
> \> #### Required license:\
> \>\
> \> Cortex XDR with the Cortex Cloud Posture Management or Cortex Cloud Runtime Security with Application Security Add-on.

[/only]

[only CLOUD]

> Create automated pull requests to fix multiple security issues in a single bulk operation.\
> \
> \> #### Required license:\
> \>\
> \> Cortex Cloud Posture Management or Cortex Cloud Runtime Security, together with the Application Security add-on.

[/only]

Server: `https://api-yourfqdn`

Tag `Remediations`

**POST** `/public_api/appsec/v1/issues/fix/trigger_fix_pull_request` (TriggerFixPr)
Request body (application/json, required):
- `TriggerFixPrPayload`
Responses:
- 200: Ok
  - `TriggerFixPrResponse`

Schemas:
- `TriggerFixPrPayload` (object)
  - `fixBranchName` (string): The branch name for the fix pull request. If not specified, a custom branch will be used.
  - `issueIds` (array of string, required): A list of unique identifiers for the issues to be fixed. Maximum 10 IDs per request.
  - `title` (string): The title for the fix pull request. If not specified, a default message will be used.
- `TriggerFixPrResponse` (object)
  - `error` (string): Error details if the process fails.
  - `message` (string, required): Error message if the process fails.
  - `remediationId` (string): Unique identifier to track the remediation process
  - `status` (string): Overall process status.
  - `triggeredPrs` (array of `TriggeredPr`, required): Status of each issue.
- `TriggeredPr` (object)
  - `issueId` (string, required): A unique identifier for issue.
  - `status` (string, required, enum: triggered, automated_fix_not_available): PR status. Possible values: -`triggered`: If the PR is in triggered state. -`automated_fix_not_available`: If the PR is in automated_fix_not_available state.

## Get Fix Status

[only XSIAM]

> Retrieves the fix status of remediation processes using the remediation ID.\
> \
> \> #### Required license:\
> \>\
> \> Cortex XSIAM Premium. In Cortex XSIAM Enterprise and Cortex NG SIEM, requires the Cortex Cloud Posture Management add-on. Not supported in XSIAM Enterprise Plus.

[/only]

[only XDR]

> Retrieves the fix status of remediation processes using the remediation ID.\
> \
> \> #### Required license:\
> \>\
> \> Cortex XDR with the Cortex Cloud Posture Management or Cortex Cloud Runtime Security with Application Security Add-on.

[/only]

[only CLOUD]

> Retrieves the fix status of remediation processes using the remediation ID.\
> \
> \> #### Required license:\
> \>\
> \> Cortex Cloud Posture Management or Cortex Cloud Runtime Security, together with the Application Security add-on.

[/only]

Server: `https://api-yourfqdn`

Tag `Remediations`

**GET** `/public_api/appsec/v1/issues/fix/{remediationId}` (GetFixStatus)
Path parameters: `remediationId` (string, required): Remediation Id
Responses:
- 200: Ok
  - `FixStatus`

Schemas:
- `FixStatus` (object)
  - `isProcessDone` (boolean, required): Indicates whether all remediation processes are complete.
  - `results` (array of `SaveFixResult`, required): Remediation results grouped by repository.
- `SaveFixResult` (object)
  - `errorMessage` (string): Error details if the process failed.
  - `failureIssueIds` (array of string, required) Items: Issues Ids that could not be fixed.
  - `prUrl` (string): URL of the created pull request.
  - `remediationRepositoryId` (string, required): Internal repository identifier.
  - `successfulIssueIds` (array of string, required) Items: Issues Ids that were successfully fixed.
