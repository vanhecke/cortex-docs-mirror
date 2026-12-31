# CallRecordingExpirationDays
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_TEAMS_TENANT
FID: 160001509
FType: CallRecordingExpirationDays is not enforced
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/callrecordingexpirationdays

## Description

This setting controls the expiration of recorded 1:1 calls, measured in days. Recommended Value: Should be equal to [ 60 ]

## Remediation

Remediation Instructions: Use 'Connect-MicrosoftTeams' powershell cmdlet to connect to MicrosoftTeams module. Use the following command to update the configuration to recommended value. Run 'Set-CsTeamsCallingPolicy -Identity Global -CallRecordingExpirationDays 60'.
