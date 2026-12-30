# Stop clear text credentials exposure

ID: posture/finding-rules-stop-clear-text-credentials-exposure
Severity: Low
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Prevent the exposure of clear text credentials, such as passwords or API keys, in configuration files, logs, or network traffic to avoid unauthorized access or compromise. Recommended Value: Should be equal to [ true ]

## Response

Remediation Instructions: Review this security control list of exposed entities. Research why those entities are using LDAP in clear text. Remediate the issues and stop the exposure. After confirming remediation, we recommend you configure the requirement of domain controller level LDAP signing. To achieve a full score, you must remediate all exposed entities.
