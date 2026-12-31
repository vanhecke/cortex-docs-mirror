# Azure Storage account diagnostic setting for file is disabled
Sev: Informational
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AZURE_STORAGE_ACCOUNT
Clouds: AZURE
FID: 60000999
FType: Azure Storage account diagnostic setting for file is disabled
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1685.002 (T1685.002)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/azure-storage-account-diagnostic-setting-for-file-is-disabled

## Description

Azure Storage account file diagnostic settings being disabled presents a significant security risk. Disabling these settings prevents the logging of crucial activities and events within the storage account, hindering threat detection and incident response capabilities. Azure Storage accounts utilize diagnostic settings to capture operational and security-related events. Disabling these settings eliminates the ability to monitor access attempts, data modifications, and other potentially malicious activities. This lack of visibility makes it difficult to detect and respond to unauthorized access, data breaches, or other security incidents. Untrusted IPs accessing the storage account will go unnoticed, leading to potential compromise. The impact of this misconfiguration is a substantial reduction in security monitoring and incident response capabilities. Without diagnostic logs, identifying and remediating security breaches becomes significantly more challenging, increasing the risk of data loss, regulatory non-compliance, and reputational damage. Enabling diagnostic logging provides comprehensive monitoring and facilitates rapid response to security threats. To mitigate this misconfiguration, enable diagnostic logging for all Azure Storage account files. Configure the settings to capture relevant logs, including 'read', 'write', and 'delete' operations. Regularly review the logs for suspicious activities and ensure that they are appropriately retained and analyzed. Consider integrating these logs into your Security Information and Event Management (SIEM) system for centralized monitoring and threat detection.

## Remediation

Manual steps: Azure Storage Account - Manual remediation steps: Log in to Azure Portal Navigate to the Storage Accounts dashboard Click on the reported Storage account Under the 'Monitoring' menu, click on 'Diagnostic settings' Select the file resource Under 'Diagnostic settings', click on 'Add diagnostic setting' At the top, enter the 'Diagnostic setting name' Under 'Logs', select all the checkboxes under 'Categories' Under 'Destination details', select the destination for logging Click on 'Save'
