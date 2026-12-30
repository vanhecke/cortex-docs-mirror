# AttendeeIdentityMasking

ID: posture/finding-rules-attendeeidentitymasking
Severity: Medium
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

This setting controls whether meeting and webinar organizers can hide the names and photos of attendees from other attendees in the stage, roster, and chat. For more information, see Allow meeting and webinar organizers to hide the names of attendees. Recommended Value: Should be equal to [ Enabled ]

## Response

Remediation Instructions: Use 'Connect-MicrosoftTeams' powershell cmdlet to connect to MicrosoftTeams module. Use the following command to update the configuration to recommended value. Run 'Set-CsTeamsMeetingPolicy -Identity Global -AttendeeIdentityMasking Enabled'.
