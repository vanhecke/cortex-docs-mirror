# Azure Batch Account configured with overly permissive network access
Sev: High
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AZURE_BATCH_ACCOUNT
Clouds: AZURE
FID: 60000852
FType: Azure Batch Account configured with overly permissive network access
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/azure-batch-account-configured-with-overly-permissive-network-access

## Description

Azure Batch Accounts with unrestricted network access are vulnerable to unauthorized access and compromise. Publicly accessible Batch Accounts allow any entity to connect and potentially execute malicious code or exfiltrate data. Azure Batch Accounts misconfiguration exposes the account to attacks from untrusted IPs. Malicious actors could exploit this open access to deploy malware, access sensitive data, or perform denial-of-service attacks. Restricting access mitigates these risks significantly. The impact of this misconfiguration could include data breaches, unauthorized resource consumption, and service disruptions. Enforcing restricted network access ensures only authorized entities can interact with the Batch Account, enhancing security posture and reducing the attack surface. Implement network restrictions using either an IP firewall to allow only specific IP addresses or address ranges, or by integrating with a Virtual Network for enhanced security. Regularly review and update these allowed IP addresses and Virtual Network configurations to maintain optimal security.

## Remediation

To configure private access private endpoint, follow below URL: https://docs.microsoft.com/en-gb/azure/batch/private-connectivity#azure-portal To disable public network, follow below URL: https://docs.microsoft.com/en-gb/azure/batch/public-network-access#disable-public-network-access If Batch account is intended access from public network, restrict it to specific IP ranges. To allow public network access with specific network rules, follow below URL: https://docs.microsoft.com/en-gb/azure/batch/public-network-access#access-from-selected-public-networks
