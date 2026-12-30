# Azure Key vault Private endpoint connection is not configured

ID: posture/detection-rules-azure-key-vault-private-endpoint-connection-is-not-configured
Severity: Medium
Type: Detection
MITRE: T1685 (T1685) (T1685)
Tactics: TA0112 (TA0112) (TA0112)
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Azure Key Vaults lacking private endpoint connections expose sensitive data to unauthorized access. This misconfiguration increases the risk of data breaches and compromises. Azure Key Vault's private endpoint functionality, enabled through Azure Private Link, allows secure access from within a virtual network. Without this configuration, Key Vaults are accessible over the public internet, increasing the attack surface and making them vulnerable to unauthorized access and data exfiltration by malicious actors. Untrusted IPs can easily access sensitive data stored within the Key Vault. The impact of this misconfiguration includes potential data breaches, unauthorized access to cryptographic keys and secrets, and subsequent compromise of applications and services relying on those keys. Implementing private endpoint connections is crucial for securing sensitive data and minimizing the risk of exploitation. It restricts access to only authorized virtual networks, thereby significantly reducing the attack surface. To mitigate this risk, ensure all Azure Key Vaults are configured with a private endpoint connection. Restrict network access using Network Security Groups (NSGs) to further limit access only to trusted virtual networks. Regularly review and update network configurations to maintain a strong security posture.

## Response

Manual steps: Azure Key Vault - Manual remediation steps: Refer following URL for configuring Private endpoints on your Key vaults: https://docs.microsoft.com/en-us/azure/key-vault/general/private-link-service NOTE: The Key vault associated with private endpoints should not be allowing access from all networks in Firewalls and virtual networks section, make sure the Selected networks are configured with restrictive Virtual networks access. Otherwise the security provided by private endpoints will not be satisfied.
