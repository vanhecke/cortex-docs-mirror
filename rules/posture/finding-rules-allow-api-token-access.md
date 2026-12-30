# Allow API Token Access

ID: posture/finding-rules-allow-api-token-access
Severity: Medium
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Enables API authentication via tokens rather than user passwords, improving security for integrations and automation. Recommended Value: Should be equal to [ true ]

## Response

Remediation Instructions: Log in to your Zendesk instance as an admin. Open Admin Center → Apps and Integrations → APIs → Zendesk API → API Configuration. Locate 'Allow API token access' setting. Enable the checkbox to allow token-based API authentication. Navigate to 'API tokens' and review active tokens. Revoke unused or unknown tokens. Generate unique, identifiable tokens per integration or user. Regularly review token usage and rotate tokens periodically.
