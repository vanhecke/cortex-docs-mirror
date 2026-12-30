# Manage Third-Party Admins

ID: posture/finding-rules-manage-third-party-admins
Severity: Low
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

This organization contains third-party administrators that need to be fully excluded from all Okta communications, including admin-related system notifications. Once enabled, you can exclude individual administrators from communications by editing their administrator records. Recommended Value: Should be equal to [ false ]

## Response

Remediation Instructions: In the Admin Console, go to Settings > Account. Click "Edit" on Third-Party Admins. Select the checkbox, and then click Save.
