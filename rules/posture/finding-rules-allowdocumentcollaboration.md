# AllowDocumentCollaboration

ID: posture/finding-rules-allowdocumentcollaboration
Severity: Medium
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

This setting lets users edit a document from within the Teams meeting window, thereby enabling real-time coauthoring in the meeting. Recommended Value: Should be equal to [ ]

## Response

Remediation Instructions: Use 'Connect-MicrosoftTeams' powershell cmdlet to connect to MicrosoftTeams module. Use the following command to update the configuration to recommended value. Run 'Set-CsTeamsMeetingPolicy -Identity Global -AllowDocumentCollaboration'.
