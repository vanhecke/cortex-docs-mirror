# VoiceIsolation

ID: posture/finding-rules-voiceisolation
Severity: Medium
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Controls whether users with this policy can use voice isolation in Teams calls and meetings. To learn more, see Manage voice isolation for your users' Microsoft Teams calls and meetings. Recommended Value: Should be equal to [ Disabled ]

## Response

Remediation Instructions: Use 'Connect-MicrosoftTeams' powershell cmdlet to connect to MicrosoftTeams module. Use the following command to update the configuration to recommended value. Run 'Set-CsTeamsMeetingPolicy -Identity Global -VoiceIsolation Disabled'.
