# Block admins to set passwords for Zendesk

ID: posture/finding-rules-block-admins-to-set-passwords-for-zendesk
Severity: Medium
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Restrict administrators from setting passwords in Zendesk to ensure secure and user-driven password management. Recommended Value: Should be equal to [ true ]

## Response

Remediation Instructions: To let administrators set passwords for users In Admin Center, click Account in the sidebar, then select Security > Advanced. On the Passwords tab, verify Enable admins to set passwords is not selected. You must be the account owner to see this setting. Click Save.
