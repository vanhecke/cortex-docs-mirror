# AllowOrgWideTeamCreation
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_TEAMS_TENANT
FID: 160001516
FType: AllowOrgWideTeamCreation is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/alloworgwideteamcreation

## Description

Determines whether a user is allowed to create an org-wide team. Set this value to True to allow or False to prohibit. Recommended Value: Should be equal to [ false ]

## Remediation

Remediation Instructions: Use 'Connect-MicrosoftTeams' powershell cmdlet to connect to MicrosoftTeams module. Use the following command to update the configuration to recommended value. Run 'Set-CsTeamsChannelsPolicy -Identity Global -AllowOrgWideTeamCreation $false'.
