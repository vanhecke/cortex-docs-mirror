# Azure Key Vault Purge protection is not enabled
Sev: Low
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AZURE_KEY_VAULT
Clouds: AZURE
FID: 60000545
FType: Azure Key Vault Purge protection is not enabled
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/azure-key-vault-purge-protection-is-not-enabled

## Description

Azure Key Vaults without purge protection enabled are vulnerable to malicious deletion, resulting in irretrievable data loss and service disruption. This misconfiguration exposes sensitive data stored within the vault to unauthorized access or permanent deletion. Azure Key Vault's purge protection feature mandates a retention period for soft-deleted key vaults. Disabling this setting removes this safeguard, allowing attackers to permanently delete the vault and its contents bypassing recovery mechanisms. A compromised account or exploited system could leverage this misconfiguration for data exfiltration or denial-of-service. The impact of a compromised key vault is severe, leading to data breaches, regulatory non-compliance, and significant financial losses. Maintaining purge protection is crucial for data resilience and business continuity. By enforcing a retention period, organizations can recover from accidental or malicious deletions, minimizing the impact of security incidents. To mitigate this risk, enable purge protection on all Azure Key Vaults. Regularly audit the configuration of your key vaults to ensure the setting remains enabled. Implement robust access control policies, restricting 'delete' permissions to only authorized personnel. Consider enabling additional security features like network restrictions and multi-factor authentication for enhanced protection.

## Remediation

Log in to Azure portal Navigate to 'Key vaults', and select the reported key vault from the list Under 'Settings' select 'Properties' For 'Purge protection' click on 'Enable Purge protection (enforce a mandatory retention period for deleted vaults and vault objects)' Click on 'Save'
