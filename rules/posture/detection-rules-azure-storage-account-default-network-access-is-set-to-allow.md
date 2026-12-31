# Azure Storage Account default network access is set to 'Allow'
Sev: High
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AZURE_STORAGE_ACCOUNT
Clouds: AZURE
FID: 60000291
FType: Azure Storage Account default network access is set to 'Allow'
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1685 (T1685)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/azure-storage-account-default-network-access-is-set-to-allow

## Description

Azure Storage accounts with default network access set to 'Allow' are susceptible to unauthorized data access. This misconfiguration exposes storage account resources to any network, increasing the risk of data breaches and unauthorized modifications. Azure Storage accounts offer a 'Network rules' setting to control inbound traffic. By default, 'Allow' grants access from any IP address. Untrusted IPs can exploit this, leading to data exfiltration, ransomware attacks, or malicious data manipulation. Restricting network access enhances security posture significantly. The impact of this misconfiguration includes data breaches, unauthorized resource modification, and potential compliance violations. Implementing strong access controls through network rules is crucial to protect sensitive data and maintain regulatory compliance. Restricting access to only authorized networks minimizes the attack surface. To mitigate this risk, configure your Azure Storage accounts to explicitly allow access only from trusted IP addresses or virtual networks. Utilize the 'Network rules' setting within the storage account configuration to define specific allowed networks. Regularly review and update these rules as your infrastructure evolves.

## Remediation

Manual steps: Azure Storage Account - Manual remediation steps: To change the default network access rule, follow below URL: https://learn.microsoft.com/en-us/azure/storage/common/storage-network-security?tabs=azure-portal#change-the-default-network-access-rule
