# Azure Key Vault secret has no expiration date (RBAC Key vault)
Sev: Low
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AZURE_KEY_VAULT
Clouds: AZURE
FID: 60000253
FType: Azure Key Vault secret has no expiration date (RBAC Key vault)
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1685 (T1685)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/azure-key-vault-secret-has-no-expiration-date-rbac-key-vault

## Description

Azure Key Vault storing secrets without expiration dates pose a significant security risk. Secrets lacking expiration dates remain accessible indefinitely, increasing the impact of a compromise. Azure Key Vault secrets, by default, can be configured with expiration dates. Failing to set expiration dates allows attackers who gain unauthorized access to retain access to sensitive information for extended periods. This significantly increases the potential for data breaches and lateral movement within the environment. A misconfigured Key Vault secret without an expiration date extends the window of opportunity for malicious actors. This results in prolonged unauthorized access to sensitive data, potentially leading to data exfiltration, service disruption, and significant financial or reputational damage. Implementing expiration dates and regular rotation is crucial for minimizing the impact of any potential compromise. To mitigate this risk, enforce expiration dates for all Key Vault secrets. Regularly rotate secrets according to a defined schedule. Implement automated processes for secret rotation and renewal to ensure consistent compliance. Monitor and audit access to Key Vaults to promptly detect and respond to any unauthorized activity.

## Remediation

Manual steps: Azure Key Vault - Manual remediation steps: Log in to the Azure portal. Select 'All services' > 'Key vaults'. Select the Key vault instance where the secrets are stored. Select 'Secrets', and select the secret that you need to modify. Select the current version. Set the expiration date. 'Save' your changes.
