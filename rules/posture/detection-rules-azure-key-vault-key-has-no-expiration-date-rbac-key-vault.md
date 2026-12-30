# Azure Key Vault Key has no expiration date (RBAC Key vault)

ID: posture/detection-rules-azure-key-vault-key-has-no-expiration-date-rbac-key-vault
Severity: Low
Type: Detection
MITRE: T1685 (T1685) (T1685)
Tactics: TA0112 (TA0112) (TA0112)
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Azure Key Vault keys with out expiration dates represent a significant security risk. Keys without expiration dates remain accessible indefinitely, increasing the impact of a compromise. Azure Key Vault keys store sensitive information, such as encryption keys and certificates. A key without an expiration date can be exploited indefinitely if compromised, enabling attackers to maintain persistent access to resources and data. Failure to enforce expiration dates increases the attack surface. The impact of this misconfiguration is prolonged data exposure and potential breaches. Establishing expiration dates and rotating keys regularly mitigates risks by limiting the lifetime of compromised credentials and enhancing security posture. This best practice ensures that access is temporary, reducing the window of opportunity for attackers. To remediate, set expiration dates for all Azure Key Vault keys and implement a regular key rotation schedule. Regularly review and update key permissions, ensuring only authorized entities have access. Monitor key access logs for suspicious activity.

## Response

Manual steps: Azure Key Vault - Manual remediation steps: Log in to the Azure portal. Select 'All services' > 'Key vaults'. Select the Key vault where the key is stored. Select 'Keys', and select the key that you need to modify. Select the current version. Set the expiration date. 'Save' your changes.
