# LimitPresenterRolePermissions

ID: posture/finding-rules-limitpresenterrolepermissions
Severity: Medium
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Reduces presenter role permissions for your tenant. To learn more, see Limit presenter role permissions for your org. Recommended Value: Should be equal to [ true ]

## Response

Remediation Instructions: Use 'Connect-MicrosoftTeams' powershell cmdlet to connect to MicrosoftTeams module. Use the following command to update the configuration to recommended value. Run 'Set-CsTeamsMeetingConfiguration -LimitPresenterRolePermissions $true'.
