# AllowBreakoutRooms

ID: posture/finding-rules-allowbreakoutrooms
Severity: Low
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

This setting enables the Breakout Rooms functionality. Recommended Value: Should be equal to [ false ]

## Response

Remediation Instructions: Use 'Connect-MicrosoftTeams' powershell cmdlet to connect to MicrosoftTeams module. Use the following command to update the configuration to recommended value. Run 'Set-CsTeamsMeetingPolicy -Identity Global -AllowBreakoutRooms $false'.
