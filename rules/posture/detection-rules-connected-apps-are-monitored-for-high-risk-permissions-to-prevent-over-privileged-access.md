# Connected apps are monitored for high-risk permissions to prevent over-privileged access

ID: posture/detection-rules-connected-apps-are-monitored-for-high-risk-permissions-to-prevent-over-privileged-access
Severity: Low
Type: Detection
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

3rd Party plugins or integrations often request broad permissions, such as the ability to read all files, delete data, or impersonate administrators. If these high-severity apps are compromised, attackers can bypass traditional security controls like MFA to exfiltrate sensitive data. To maintain a secure SaaS environment, ensure that all connected apps are reviewed for high-risk scopes and that over-privileged or untrusted plugins are identified and revoked

## Response

NA
