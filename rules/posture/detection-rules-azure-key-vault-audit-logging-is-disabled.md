# Azure Key Vault audit logging is disabled
Sev: Informational
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AZURE_KEY_VAULT
Clouds: AZURE
FID: 60000224
FType: Azure Key Vault audit logging is disabled
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1685.002 (T1685.002)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/azure-key-vault-audit-logging-is-disabled

## Description

Azure Key Vaults lacking audit logging pose a significant security risk, leaving access and modification events unmonitored. This lack of visibility hinders incident response and compliance efforts. Azure Key Vault's audit logging functionality records all access attempts and administrative changes. Disabling this feature prevents detection of unauthorized access, data breaches, or malicious modifications to sensitive cryptographic keys and secrets. Attackers could exploit this misconfiguration to steal secrets without triggering alerts. The impact of this misconfiguration is substantial, potentially leading to data breaches, service disruption, and regulatory non-compliance. Maintaining comprehensive audit logs enables timely detection and remediation of security incidents, strengthens accountability, and aids in meeting compliance requirements. Enable audit logging on all Azure Key Vaults. Regularly review audit logs for suspicious activity. Implement a system for alerting on critical events within the logs, allowing for immediate response to potential threats. Ensure that storage for these logs is adequately secured and protected from unauthorized access.

## Remediation

Manual steps: Azure Key Vault - Manual remediation steps: Log in to Azure portal Select 'Key vaults' Select the key vault instance to modify Select 'Diagnostic settings' under 'Monitoring' Click on '+Add diagnostic setting' Specify a 'Diagnostic settings name', Under 'Category details' section, Under Log, select 'AuditEvent' Under section 'Destination details', If you select 'Send to Log Analytics workspace', set the 'Subscription' and 'Log Analytics workspace' If you select 'Archive to storage account', set the 'Subscription', 'Storage account' and 'Retention (days)' If you select 'Stream to an event hub', set the 'Subscription', 'Event hub namespace', 'Event hub name' and 'Event hub policy name' If you select 'Send to partner solution', set the 'Subscription' and 'Destination' Click on 'Save'
