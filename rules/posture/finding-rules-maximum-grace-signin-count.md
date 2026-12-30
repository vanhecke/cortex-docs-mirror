# Maximum Grace Signin Count

ID: posture/finding-rules-maximum-grace-signin-count
Severity: Medium
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Sets the maximum number of times users can sign in before Workday requires them to enroll 1 of the multifactor authentication types you've enabled for them. Set to zero to enforce multifactor authentication enrollment for all users. Recommended Value: At most [ 1 ]

## Response

Remediation Instructions: Log into the application. Click on the profile icon from the top right. Click on 'Workbench'. Click on 'Account Administration'. Navigate to the 'Actions' section and click on 'Edit Tenant Setup-Security'. Select a suggested value for the 'Maximum Grace Signin Count' checkbox. Select an option from the list under 'Maximum Grace Signin Count. Click on the 'OK' button at the bottom.
