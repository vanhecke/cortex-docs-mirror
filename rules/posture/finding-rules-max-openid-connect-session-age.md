# Max OpenID Connect Session Age

ID: posture/finding-rules-max-openid-connect-session-age
Severity: High
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

This number is the maximum OpenID Connect session age in minutes before your OIDC provider requires users to reauthenticate. Recommended Value: At most [ 15 ]

## Response

Remediation Instructions: Log into the application. Click on the profile icon from the top right. Click on 'Workbench'. Click on 'Account Administration'. Navigate to the 'Actions' section and click on 'Edit Tenant Setup-Security'. Select a suggested value for the 'Enable Native Multi-Factor Authentication' checkbox. Select an option from the list under 'Enable Native Multi-Factor Authentication'. Click on the 'OK' button at the bottom.
