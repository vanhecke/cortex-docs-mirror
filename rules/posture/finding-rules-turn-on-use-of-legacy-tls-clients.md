# Turn on use of legacy TLS clients

ID: posture/finding-rules-turn-on-use-of-legacy-tls-clients
Severity: Medium
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Exchange Online no longer supports use of TLS1.0 and TLS1.1. Recommended Value: Should be equal to [ false ]

## Response

Remediation Instructions: Log in to 'Exchange admin center'. Navigate to 'Settings' page from left panel. Click on 'Mail flow' setting name. On the 'Mail flow settings' panel, select suggested value for 'Turn on use of legacy TLS clients' under 'Security' section. Click on 'Save'.
