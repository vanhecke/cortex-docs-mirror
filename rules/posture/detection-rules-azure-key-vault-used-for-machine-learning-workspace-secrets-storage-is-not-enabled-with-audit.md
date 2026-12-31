# Azure Key vault used for machine learning workspace secrets storage is not enabled with audit logging
Sev: Informational
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AZURE_KEY_VAULT
Clouds: AZURE
FID: 60000920
FType: Azure Key vault used for machine learning workspace secrets storage is not enabled with audit logging
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/azure-key-vault-used-for-machine-learning-workspace-secrets-storage-is-not-enabled-with-audit

## Description

Azure Key vaults storing machine learning workspace secrets lacking audit logging present a significant security risk. Azure Key vaults provide secure storage for sensitive information, including machine learning workspace secrets. Disabling audit logging prevents monitoring of access attempts, hindering detection of unauthorized access or data breaches. Attackers could potentially exploit this misconfiguration to steal secrets, leading to unauthorized access to the machine learning workspace and its resources. The impact of this misconfiguration includes data breaches, loss of intellectual property, and potential financial losses. Enabling audit logging provides a crucial audit trail, facilitating investigation and response to security incidents. This best practice ensures accountability and enhances the overall security posture. To mitigate this, ensure audit logging is enabled on all Azure Key vaults storing machine learning workspace secrets. Regularly review the audit logs for suspicious activity.

## Remediation

Log in to Azure portal Select 'Key vaults' Select the key vault instance to modify Select 'Diagnostic settings' under 'Monitoring' Click on '+Add diagnostic setting' In the 'Diagnostic setting' page, Select the Logs, Metrics and Destination details as per your business requirements. Click on 'Save'
