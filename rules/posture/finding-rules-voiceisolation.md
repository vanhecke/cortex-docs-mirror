# VoiceIsolation
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_TEAMS_TENANT
FID: 160001582
FType: VoiceIsolation is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/voiceisolation

## Description

Controls whether users with this policy can use voice isolation in Teams calls and meetings. To learn more, see Manage voice isolation for your users' Microsoft Teams calls and meetings. Recommended Value: Should be equal to [ Disabled ]

## Remediation

Remediation Instructions: Use 'Connect-MicrosoftTeams' powershell cmdlet to connect to MicrosoftTeams module. Use the following command to update the configuration to recommended value. Run 'Set-CsTeamsMeetingPolicy -Identity Global -VoiceIsolation Disabled'.
