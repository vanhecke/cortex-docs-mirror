# ChannelRecordingDownload

ID: posture/finding-rules-channelrecordingdownload
Severity: Medium
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

This setting controls how channel meeting recordings are saved, permissioned, and who can download them. Recommended Value: Should be equal to [ Block ]

## Response

Remediation Instructions: Use 'Connect-MicrosoftTeams' powershell cmdlet to connect to MicrosoftTeams module. Use the following command to update the configuration to recommended value. Run 'Set-CsTeamsMeetingPolicy -Identity Global -ChannelRecordingDownload Block'.
