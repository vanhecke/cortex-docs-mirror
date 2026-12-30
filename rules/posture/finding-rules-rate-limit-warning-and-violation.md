# Rate limit warning and violation

ID: posture/finding-rules-rate-limit-warning-and-violation
Severity: Low
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Warnings are triggered when the organization's rate limit usage exceeds the threshold. Currently, the threshold is set at 60% for API products and at 90% for workforce products. Violations occur when the organization's rate limit usage reaches 100%. Recommended Value: Should be equal to [ true ]

## Response

Remediation Instructions: Log into the Okta Admin Console using the Admin Account. Navigate to Settings > Account. In the Admin email notifications section, click on "Edit," then go to the Global notifications. Checkbox: rate limit warning and violation. Click "Save".
