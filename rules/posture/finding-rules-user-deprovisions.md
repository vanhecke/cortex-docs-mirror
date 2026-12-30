# User deprovisions

ID: posture/finding-rules-user-deprovisions
Severity: Low
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

User deploys provisioning notifications to Admin. Recommended Value: Should be equal to [ true ]

## Response

Remediation Instructions: Log into the Okta Admin Console with your Admin account. Navigate to Settings > Account. In the Admin email notifications section, click on Edit; go to the Global notifications. Checkbox user deprovisioning. Click "Save".
