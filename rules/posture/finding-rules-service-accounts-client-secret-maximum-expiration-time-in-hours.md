# Service Accounts Client Secret Maximum Expiration Time (In hours)

ID: posture/finding-rules-service-accounts-client-secret-maximum-expiration-time-in-hours
Severity: High
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Manage the maximum allowed expiration for client secrets created for Atlas service accounts. You can still change individual client secret expiration time when managing the service account. Recommended Value: At most [ 2160 ]

## Response

Remediation Instructions: Log into the application. Select an organization by clicking the dropdown menu in the upper left corner. Click on the 'Organization Settings' option from the bottom of the left side panel. Edit the 'Service Accounts Client Secret Maximum Expiration Time' to the suggested value.
