# Azure Key Vault Key has no expiration date (Non-RBAC Key vault)

ID: posture/detection-rules-azure-key-vault-key-has-no-expiration-date-non-rbac-key-vault
Severity: Low
Type: Detection
MITRE: T1685 (T1685) (T1685)
Tactics: TA0112 (TA0112) (TA0112)
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Azure Key Vault lacking key expiration dates represent a significant security risk. Keys without expiration are vulnerable to prolonged exploitation if compromised. Azure Key Vault keys are crucial for securing sensitive data and applications. Failing to set expiration dates on these keys eliminates a critical control for mitigating risks from compromised or leaked keys. Attackers could maintain access indefinitely, leading to data breaches, service disruption, and potentially significant financial losses. The impact of this misconfiguration is the potential for persistent unauthorized access to sensitive data and resources. Implementing key expiration enforces a proactive security posture, limiting the duration of any compromise and reducing the potential damage. Regular key rotation minimizes the window of vulnerability. To remediate this, ensure each key in Azure Key Vault has a defined expiration date. Establish a key rotation schedule to regularly renew keys, reducing the lifetime of any compromised key. This best practice significantly improves security posture and reduces risk of a data breach.

## Response

Manual steps: Azure Key Vault - Manual remediation steps: Log in to the Azure portal Select 'All services' > 'Key vaults' Select the Key vault where the key is stored Select 'Keys', and select the key that you need to modify Select the current version Set the expiration date 'Save' your changes
