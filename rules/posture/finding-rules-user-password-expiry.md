# User password expiry

ID: posture/finding-rules-user-password-expiry
Severity: Medium
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

This setting is used to set password expiry. When the password expires, the system will prompt a user to change the password upon the next login. Recommended Value: Should be one of these values: [ 30 Days ], [ 60 Days ], [ 90 Days ]

## Response

Remediation Instructions: Log into the application. Click on the 'profile icon' at the bottom left panel. Select the team. Click on 'Team settings' option. Click on 'Advanced Security' from the extended left panel. Navigate to the 'Secure password configuration' section. Select the checkbox next to 'Enable secure password configuration'. Select the checkbox next to 'User password expires in'. Select the suggested value for 'User password expires in' from the drop-down. Click on the 'Save' button.
