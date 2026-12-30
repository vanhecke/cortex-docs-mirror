# Organization level: Allow sharing with guests

ID: posture/finding-rules-organization-level-allow-sharing-with-guests
Severity: High
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

This setting Allow sharing with guests outside of the domains. They will only have access to the content shared directly with them. Recommended Value: Should be equal to [ false ]

## Response

Remediation Instructions: Log into the application. Click on the 'profile icon' from the top right corner. Click on the 'Admin Console' menu. In the Admin panel, click on 'Security' from the left-hand menu. Scroll down to the 'Sharing' section under Security settings. Navigate to the 'Restrict Domains for Sharing' section. Enter the domains you want to allow for sharing, separating multiple domains with commas (e.g., example.com, anotherdomain.com). Toggle the 'Restrict domains for sharing' option to enable it. Uncheck the option for 'Allow sharing with guests' as per the suggested value.
