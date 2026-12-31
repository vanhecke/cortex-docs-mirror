# Azure Key Vault secret has no expiration date (Non-RBAC Key vault)
Sev: Low
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AZURE_KEY_VAULT
Clouds: AZURE
FID: 60000650
FType: Azure Key Vault secret has no expiration date (Non-RBAC Key vault)
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1685 (T1685)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/azure-key-vault-secret-has-no-expiration-date-non-rbac-key-vault

## Description

Azure Key Vault without secret expiration dates pose a significant security risk. Secrets lacking expiration dates can remain accessible indefinitely, even after compromise or accidental exposure. Azure Key Vault secrets store sensitive information, including cryptographic keys and connection strings. Without expiration dates, compromised secrets cannot be easily revoked, potentially leading to prolonged data breaches and unauthorized access. Attackers could exploit this misconfiguration to maintain persistent access to sensitive resources. The impact of this misconfiguration is severe, potentially resulting in data breaches, unauthorized access to sensitive systems, and compliance violations. Implementing expiration dates and regular rotation mitigates these risks by limiting the lifetime of compromised secrets, reducing the window of opportunity for attackers. To remediate this, enforce a policy requiring all Azure Key Vault secrets to have defined expiration dates. Regularly rotate secrets according to a defined schedule, ensuring timely updates and reducing the risk of prolonged exposure. Establish automated processes for secret rotation and renewal to minimize manual intervention and ensure consistency.

## Remediation

Manual steps: Azure Key Vault - Manual remediation steps: Log in to the Azure portal Select 'All services' > 'Key vaults' Select the Key vault instance where the secrets are stored Select 'Secrets', and select the secret that you need to modify Select the current version Set the expiration date 'Save' your changes
