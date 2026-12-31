# Azure Storage account diagnostic setting for table is disabled
Sev: Informational
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AZURE_STORAGE_ACCOUNT
Clouds: AZURE
FID: 60001001
FType: Azure Storage account diagnostic setting for table is disabled
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1685.002 (T1685.002)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/azure-storage-account-diagnostic-setting-for-table-is-disabled

## Description

Azure Storage account tables lacking diagnostic logging present a significant security risk. Disabling this feature prevents the capture of crucial operational, performance, and security events within these tables. The diagnostic setting controls the logging of various activities within Azure Storage account tables. Without these logs, unauthorized access, data breaches, or malicious activities may go undetected, leading to data loss, regulatory non-compliance, and reputational damage. Attackers could exploit this lack of visibility to remain undetected. The impact of this misconfiguration is the inability to monitor and respond effectively to security incidents. Enabling diagnostic logging provides essential auditing capabilities, facilitating timely detection and response to threats and enabling forensic analysis in case of a security breach. Proactive monitoring improves overall security posture. To mitigate this risk, enable diagnostic logging for all Azure Storage account tables. Configure these logs to send data to a storage account or Log Analytics workspace for centralized monitoring and analysis. Regularly review the logs for suspicious activities.

## Remediation

Manual steps: Azure Storage Account - Manual remediation steps: Log in to Azure Portal Navigate to the Storage Accounts dashboard Click on the reported Storage account Under the 'Monitoring' menu, click on 'Diagnostic settings' Select the table resource Under 'Diagnostic settings', click on 'Add diagnostic setting' At the top, enter the 'Diagnostic setting name' Under 'Logs', select all the checkboxes under 'Categories' Under 'Destination details', select the destination for logging Click on 'Save'
