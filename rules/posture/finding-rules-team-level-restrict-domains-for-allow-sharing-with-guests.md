# Team Level: Restrict domains for allow sharing with guests

ID: posture/finding-rules-team-level-restrict-domains-for-allow-sharing-with-guests
Severity: High
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

This setting allow sharing with guests outside restricted domains. They will only have access to the content shared directly with them. Recommended Value: Should be equal to [ true ]

## Response

Remediation Instructions: Log into the application. Click on the 'profile icon' from the top right corner. Click on the 'Admin Console' menu. Click on the 'Teams' menu from the left panel. Click on the team name and the expand the right sidebar panel. Navigate to the 'Settings' tab section. Enter the domain name in text box & click on 'Add' button. Toggle the button for 'Restrict allowed domains' as per the suggested value. Uncheck the checkbox for allowing the sharing with guests.
