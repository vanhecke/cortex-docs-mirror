# Azure Storage account diagnostic setting for blob is disabled
Sev: Informational
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AZURE_STORAGE_ACCOUNT
Clouds: AZURE
FID: 60000998
FType: Azure Storage account diagnostic setting for blob is disabled
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1685.002 (T1685.002)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/azure-storage-account-diagnostic-setting-for-blob-is-disabled

## Description

Azure Storage accounts lacking diagnostic logging for blobs present a significant security risk. Disabling this feature hinders the ability to detect and respond to malicious activities targeting blob storage. The diagnostic setting within Azure Storage accounts controls the logging of various events related to blob storage operations. Without these logs, suspicious activities like unauthorized access, data exfiltration, or malicious modifications may go undetected, leaving the organization vulnerable to data breaches and compliance violations. Attackers could exploit this lack of visibility to gain unauthorized access to sensitive data stored in blobs. The impact of this misconfiguration is a blind spot in security monitoring, making incident response and threat hunting significantly more difficult. Enabling diagnostic logging provides crucial audit trails, allowing security teams to quickly identify and respond to suspicious behavior. This proactive approach helps maintain data integrity, comply with regulatory requirements, and enhance the overall security posture. To mitigate this, ensure diagnostic logging is enabled for all Azure Storage account blobs. Configure diagnostic settings to capture relevant logs, including write, delete, and read operations. Regularly review these logs to identify anomalies and promptly address any suspicious activities.

## Remediation

Manual steps: Azure Storage Account - Manual remediation steps: Log in to Azure Portal Navigate to the Storage Accounts dashboard Click on the reported Storage account Under the 'Monitoring' menu, click on 'Diagnostic settings' Select the blob resource Under 'Diagnostic settings', click on 'Add diagnostic setting' At the top, enter the 'Diagnostic setting name' Under 'Logs', select all the checkboxes under 'Categories' Under 'Destination details', select the destination for logging Click on 'Save'
