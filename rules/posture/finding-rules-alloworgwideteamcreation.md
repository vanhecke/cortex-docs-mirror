# AllowOrgWideTeamCreation

ID: posture/finding-rules-alloworgwideteamcreation
Severity: High
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Determines whether a user is allowed to create an org-wide team. Set this value to True to allow or False to prohibit. Recommended Value: Should be equal to [ false ]

## Response

Remediation Instructions: Use 'Connect-MicrosoftTeams' powershell cmdlet to connect to MicrosoftTeams module. Use the following command to update the configuration to recommended value. Run 'Set-CsTeamsChannelsPolicy -Identity Global -AllowOrgWideTeamCreation $false'.
