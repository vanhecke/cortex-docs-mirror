# Allow external users to remove themselves from your organization (recommended)

ID: posture/finding-rules-allow-external-users-to-remove-themselves-from-your-organization-recommended
Severity: Low
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Yes means that the end user can leave the organization without approval from the admin. No means that the end user will be guided to review the privacy statement and/or contact the privacy contact for approval to leave. Recommended Value: Should be equal to [ true ]

## Response

Remediation Instructions: Login to Entra Admin Portal (https://entra.microsoft.com/). Navigate to Identity->Users->User Settings from left panel. Navigate to External users. Navigate to External user leave settings section. Click on "Yes" under "Allow external users to remove themselves from your organization". Click on "Save".
