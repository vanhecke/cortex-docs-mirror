# Azure Key Vault secret has no expiration date (Non-RBAC Key vault)

ID: posture/detection-rules-azure-key-vault-secret-has-no-expiration-date-non-rbac-key-vault
Severity: Low
Type: Detection
MITRE: T1685 (T1685) (T1685)
Tactics: TA0112 (TA0112) (TA0112)
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Azure Key Vault without secret expiration dates pose a significant security risk. Secrets lacking expiration dates can remain accessible indefinitely, even after compromise or accidental exposure. Azure Key Vault secrets store sensitive information, including cryptographic keys and connection strings. Without expiration dates, compromised secrets cannot be easily revoked, potentially leading to prolonged data breaches and unauthorized access. Attackers could exploit this misconfiguration to maintain persistent access to sensitive resources. The impact of this misconfiguration is severe, potentially resulting in data breaches, unauthorized access to sensitive systems, and compliance violations. Implementing expiration dates and regular rotation mitigates these risks by limiting the lifetime of compromised secrets, reducing the window of opportunity for attackers. To remediate this, enforce a policy requiring all Azure Key Vault secrets to have defined expiration dates. Regularly rotate secrets according to a defined schedule, ensuring timely updates and reducing the risk of prolonged exposure. Establish automated processes for secret rotation and renewal to minimize manual intervention and ensure consistency.

## Response

Manual steps: Azure Key Vault - Manual remediation steps: Log in to the Azure portal Select 'All services' > 'Key vaults' Select the Key vault instance where the secrets are stored Select 'Secrets', and select the secret that you need to modify Select the current version Set the expiration date 'Save' your changes
