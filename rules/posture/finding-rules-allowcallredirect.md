# AllowCallRedirect
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_TEAMS_TENANT
FID: 160001507
FType: AllowCallRedirect is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/allowcallredirect

## Description

This setting provides the ability to configure call redirection capabilities on Teams phones. When set to Enabled users have the ability to redirect received calls. Recommended Value: Should be equal to [ Disabled ]

## Remediation

Remediation Instructions: Use 'Connect-MicrosoftTeams' powershell cmdlet to connect to MicrosoftTeams module. Use the following command to update the configuration to recommended value. Run 'Set-CsTeamsCallingPolicy -Identity Global -AllowCallRedirect Disabled'.
