# Enable for Static Analysis (SAST)

ID: posture/finding-rules-enable-for-static-analysis-sast
Severity: Medium
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Toggle this option to enable PR comments for SAST. If enabled, specify a minimum severity threshold. Additionally, select Exclude PR comments if violations are detected in test files to prevent comments on issues found in test files. Recommended Value: Should be equal to [ true ]

## Response

Remediation Instructions: Navigate to Security > Code Security > Settings. In Repository Settings, click Global PR Comment Configuration. Configure the settings: Enable for Static Analysis (SAST): Toggle this option to enable PR comments for SAST. If enabled, specify a minimum severity threshold. Additionally, select Exclude PR comments if violations are detected in test files to prevent comments on issues found in test files. Click Save.
