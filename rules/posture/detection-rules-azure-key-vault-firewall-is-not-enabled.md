# Azure Key Vault Firewall is not enabled
Sev: High
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AZURE_KEY_VAULT
Clouds: AZURE
FID: 60000546
FType: Azure Key Vault Firewall is not enabled
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/azure-key-vault-firewall-is-not-enabled

## Description

Azure Key Vaults with disabled firewalls pose a significant security risk, allowing unauthorized access to sensitive secrets. This misconfiguration exposes the Key Vault to attacks from untrusted IPs. Azure Key Vault's firewall feature controls network access to the vault. Disabling it removes this crucial layer of protection, potentially allowing attackers to access secrets without authentication. Compromised secrets can lead to data breaches, service disruptions, and account takeovers. The impact of this misconfiguration is severe. Attackers can steal encryption keys, certificates, and other sensitive data, leading to significant financial losses, reputational damage, and regulatory non-compliance. Enabling the firewall ensures only authorized IP addresses can access the Key Vault, limiting the attack surface. To mitigate this risk, enable the firewall on all Azure Key Vaults and configure it to only allow access from trusted IP addresses or virtual networks. Regularly review and update the allowed IP list to maintain a strong security posture.

## Remediation

Log in to Azure portal Navigate to 'Key vaults', and select the reported key vault from the list Under 'Settings' select 'Networking' In order to "Allow public access from specific virtual networks and IP addresses", Click on 'Allow public access from specific virtual networks and IP addresses' Under 'Firewalls and virtual networks'. Add 'IPv4 address or CIDR'. In order to disable public access, Click on 'Disable public access'. Click on 'Save'.
