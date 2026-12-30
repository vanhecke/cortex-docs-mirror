# Bypass Login Redirect for New Accounts

ID: posture/finding-rules-bypass-login-redirect-for-new-accounts
Severity: Medium
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

When enabled, Workday sends the new Workday account emails with the login redirect URL to new hires and rehires. Recommended Value: Should be equal to [ false ]

## Response

Remediation Instructions: Log into the application. Click on the profile icon from the top right. Click on 'Workbench'. Click on 'Account Administration'. Navigate to the 'Actions' section and click on 'Edit Tenant Setup-Security'. Select the suggested value for the 'Bypass Login Redirect for New Accounts' checkbox. Select an option from the list under 'Bypass Login Redirect for New Accounts'. Click on the 'OK' button at the bottom.
