# Azure Storage account diagnostic setting for queue is disabled
Sev: Informational
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AZURE_STORAGE_ACCOUNT
Clouds: AZURE
FID: 60001000
FType: Azure Storage account diagnostic setting for queue is disabled
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1685.002 (T1685.002)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/azure-storage-account-diagnostic-setting-for-queue-is-disabled

## Description

Azure Storage account queues lacking diagnostic logging represent a significant security misconfiguration. Disabling diagnostic logging prevents the capture of crucial operational data, hindering incident response and security monitoring. The diagnostic setting for Azure Storage account queues controls the collection of logs detailing queue operations. Without these logs, unauthorized access, data breaches, or malicious activities within the queues might go undetected. Attackers could exploit this lack of visibility to remain hidden and exfiltrate sensitive data. The impact of this misconfiguration includes compromised data integrity and confidentiality, hampered incident investigation, and a lack of audit trails. Enabling diagnostic logging provides crucial visibility into queue activity, enabling prompt detection of suspicious behaviors and facilitating effective security monitoring. To mitigate this, enable diagnostic logging on all Azure Storage account queues. Configure the logging to send data to a storage account or Log Analytics workspace for centralized monitoring and analysis. Regularly review these logs to identify and address potential security issues promptly.

## Remediation

Manual steps: Azure Storage Account - Manual remediation steps: Log in to Azure Portal Navigate to the Storage Accounts dashboard Click on the reported Storage account Under the 'Monitoring' menu, click on 'Diagnostic settings' Select the queue resource Under 'Diagnostic settings', click on 'Add diagnostic setting' At the top, enter the 'Diagnostic setting name' Under 'Logs', select all the checkboxes under 'Categories' Under 'Destination details', select the destination for logging Click on 'Save'
