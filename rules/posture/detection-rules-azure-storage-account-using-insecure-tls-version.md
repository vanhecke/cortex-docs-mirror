# Azure Storage Account using insecure TLS version
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AZURE_STORAGE_ACCOUNT
Clouds: AZURE
FID: 60000656
FType: Azure Storage Account using insecure TLS version
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1600 (T1600)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/azure-storage-account-using-insecure-tls-version

## Description

Azure Storage Accounts configured with insecure TLS versions pose a significant security risk. Using outdated TLS protocols like TLS 1.0 or 1.1 leaves the storage account vulnerable to known exploits and man-in-the-middle attacks. Azure Storage Accounts rely on TLS for secure communication. Failing to enforce a minimum TLS version of 1.2 leaves the account susceptible to eavesdropping, data breaches, and unauthorized access. Attackers can exploit weaknesses in older protocols to intercept or modify data transmitted to and from the storage account. The impact of this misconfiguration could be severe, resulting in data loss, unauthorized data modification, or complete account compromise. Maintaining a minimum TLS version of 1.2 significantly reduces the attack surface and enhances the confidentiality and integrity of data stored within the account. This is critical for protecting sensitive information. To mitigate this risk, explicitly enforce TLS 1.2 or higher as the minimum accepted TLS version for all Azure Storage Accounts. Regularly review and update the TLS settings to ensure they align with the latest security best practices and address emerging vulnerabilities. Monitor for any attempts to connect using insecure protocols.

## Remediation

Manual steps: Azure Storage Account - Manual remediation steps: Log in to Azure Portal Go to Storage accounts dashboard and Click on the reported storage account Under the 'Settings' menu, click on 'Configuration' Under 'Minimum TLS version' select 'Version 1.2' from the drop down Click on 'Save'
