# AllowCallRedirect

ID: posture/finding-rules-allowcallredirect
Severity: High
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

This setting provides the ability to configure call redirection capabilities on Teams phones. When set to Enabled users have the ability to redirect received calls. Recommended Value: Should be equal to [ Disabled ]

## Response

Remediation Instructions: Use 'Connect-MicrosoftTeams' powershell cmdlet to connect to MicrosoftTeams module. Use the following command to update the configuration to recommended value. Run 'Set-CsTeamsCallingPolicy -Identity Global -AllowCallRedirect Disabled'.
