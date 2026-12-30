# Enable session timeout for web users for Docusign

ID: posture/finding-rules-enable-session-timeout-for-web-users-for-docusign
Severity: High
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Configure session timeouts for Docusign users to automatically log them out after a period of inactivity, enhancing security. Recommended Value: Should be equal to [ true ]

## Response

Remediation Instructions: In DocuSign dashboard - Go to Account > Security setting in the side panel. Set "Web App Session Timeout (minutes)" up to 120 minutes. Set "Mobile App Session Timeout (minutes)" up to 120 minutes. Suppress In Session Certificate Enforcement" option must be set to false.
