# Enable Email Notification On Account Lockout

ID: posture/finding-rules-enable-email-notification-on-account-lockout
Severity: Low
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Sends a notification to the primary email address of the user the next time they try to sign in after Workday locks their account. Recommended Value: Should be equal to [ true ]

## Response

Remediation Instructions: Log into the application. Click on the profile icon from the top right. Click on 'Workbench'. Click on 'Account Administration'. Navigate to the 'Actions' section and click on 'Edit Tenant Setup-Security'. Select a suggested value for the 'Enable Security Emails' checkbox. Select an option from the list under 'Enable Security Emails'. Click on the 'OK' button at the bottom.
