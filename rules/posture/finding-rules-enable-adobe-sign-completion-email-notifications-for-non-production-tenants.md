# Enable Adobe Sign Completion Email Notifications for Non-Production Tenants

ID: posture/finding-rules-enable-adobe-sign-completion-email-notifications-for-non-production-tenants
Severity: Low
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

By default, the recipient does not receive Adobe email notifications after signing Adobe Sign documents that were distributed through a Review Documents step business process in non-Production tenants. Select this check box to enable Adobe Sign completion email notifications. This setting is applied to Sandbox/Implementation (SBOX/IMPL) tenants. Recommended Value: Should be equal to [ false ]

## Response

Remediation Instructions: Log into the application. With the search bar in the top right corner, search for Edit Tenant Setup - Business Processes. Go to "Enable Adobe Sign Completion Email Notifications for Non-Production Tenants" select the suitable option Click on "OK" button at the bottom
