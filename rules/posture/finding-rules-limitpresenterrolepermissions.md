# LimitPresenterRolePermissions
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_TEAMS_TENANT
FID: 160001550
FType: LimitPresenterRolePermissions is not restricted
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/limitpresenterrolepermissions

## Description

Reduces presenter role permissions for your tenant. To learn more, see Limit presenter role permissions for your org. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Use 'Connect-MicrosoftTeams' powershell cmdlet to connect to MicrosoftTeams module. Use the following command to update the configuration to recommended value. Run 'Set-CsTeamsMeetingConfiguration -LimitPresenterRolePermissions $true'.
