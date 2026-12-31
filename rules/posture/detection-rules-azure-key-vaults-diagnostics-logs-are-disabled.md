# Azure Key vaults diagnostics logs are disabled
Sev: Informational
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AZURE_KEY_VAULT
Clouds: AZURE
FID: 60000495
FType: Azure Key vaults diagnostics logs are disabled
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1685.002 (T1685.002)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/azure-key-vaults-diagnostics-logs-are-disabled

## Description

Azure Key vaults with disabled diagnostic logs present a significant security risk, hindering the detection of malicious activities targeting sensitive data. Azure Key vaults store cryptographic keys and secrets crucial for application security. Disabling diagnostic logs prevents monitoring of access attempts, modifications, and other key vault operations. This lack of visibility makes detecting and responding to unauthorized access or data breaches significantly more difficult, potentially leading to data exfiltration or service disruption. The impact of this misconfiguration includes compromised secrets, unauthorized key access, and inability to track malicious activities. Enabling diagnostic logs provides crucial audit trails, enabling timely detection of suspicious behavior and facilitating incident response. This enhanced visibility strengthens the overall security posture of the key vault. To mitigate this risk, ensure diagnostic logs are enabled for all Azure Key vaults. Configure log settings to capture detailed information about all operations, including successful and failed attempts. Regularly review these logs to identify and investigate any suspicious activity.

## Remediation

Manual steps: Azure Key Vault - Manual remediation steps: Log in to the Azure portal. Navigate to 'Key vaults', and select the reported key vault from the list Select 'Diagnostic settings' under 'Monitoring' section Click on '+Add diagnostic setting' Specify a 'Diagnostic settings name', Under 'Category details' section, select the type of 'Log' that you want to enable Under section 'Destination details', If you select 'Send to Log Analytics', select the 'Subscription' and 'Log Analytics workspace' If you set 'Archive to storage account', select the 'Subscription', 'Storage account' and set the 'Retention (days)' If you set 'Stream to an event hub', select the 'Subscription', 'Event hub namespace', 'Event hub name' and set the 'Event hub policy name' Click on 'Save'
