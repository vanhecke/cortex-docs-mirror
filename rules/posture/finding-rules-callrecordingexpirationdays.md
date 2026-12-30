# CallRecordingExpirationDays

ID: posture/finding-rules-callrecordingexpirationdays
Severity: Low
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

This setting controls the expiration of recorded 1:1 calls, measured in days. Recommended Value: Should be equal to [ 60 ]

## Response

Remediation Instructions: Use 'Connect-MicrosoftTeams' powershell cmdlet to connect to MicrosoftTeams module. Use the following command to update the configuration to recommended value. Run 'Set-CsTeamsCallingPolicy -Identity Global -CallRecordingExpirationDays 60'.
