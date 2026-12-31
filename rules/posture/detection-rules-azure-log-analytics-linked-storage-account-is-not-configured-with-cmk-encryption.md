# Azure Log analytics linked storage account is not configured with CMK encryption
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AZURE_STORAGE_ACCOUNT
Clouds: AZURE
FID: 60000820
FType: Azure Log analytics linked storage account is not configured with CMK encryption
GenFinding: yes
Tactic: TA0040 (TA0040)
Tech: T1486 (T1486)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/azure-log-analytics-linked-storage-account-is-not-configured-with-cmk-encryption

## Description

Azure Log Analytics linked storage accounts lacking Customer Managed Key (CMK) encryption present a significant security risk. Untrusted actors could potentially gain unauthorized access to sensitive data stored within these accounts if a compromise occurs. Azure Log Analytics relies on linked storage accounts for data storage. The default encryption using Microsoft Managed Keys offers a basic level of protection, but it leaves control of encryption keys with Microsoft. Using CMKs allows organizations to manage their encryption keys, reducing the risk of data exposure in case of a breach or compromise of Microsoft's infrastructure. Without CMK encryption, sensitive log data is vulnerable to unauthorized access. A successful attack could lead to data exfiltration, regulatory non-compliance, and reputational damage. Implementing CMK encryption ensures stronger control and better protection of sensitive log data. This is a crucial security best practice that aligns with the principle of least privilege and reduces the potential impact of a data breach. To mitigate this misconfiguration, ensure all Azure Log Analytics linked storage accounts are configured with CMK encryption. Regularly review and update the list of trusted IP addresses associated with the storage accounts. Implement strong access control policies to limit access to only authorized personnel and services. Monitor for any unauthorized access attempts.

## Remediation

Manual steps: Azure Storage Account - Manual remediation steps: To configure encryption using CMK for existing Azure Log analytics linked storage account, follow below URL: https://learn.microsoft.com/en-us/azure/azure-monitor/logs/private-storage#customer-managed-key-data-encryption
