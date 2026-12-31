# Azure Batch account is not configured with managed identity
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AZURE_BATCH_ACCOUNT
Clouds: AZURE
FID: 60000712
FType: Azure Batch account is not configured with managed identity
GenFinding: yes
Tactic: TA0006 (TA0006)
Tech: T1552 (T1552)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/azure-batch-account-is-not-configured-with-managed-identity

## Description

Azure Batch accounts lacking managed identities present a significant security risk. Failing to utilize managed identities exposes sensitive credentials, increasing the likelihood of unauthorized access and data breaches. Azure Batch accounts rely on authentication for various operations. Without a managed identity, developers often embed credentials directly into application code. This practice creates a large attack surface; compromised credentials grant attackers full control over the Batch account and its associated resources. Furthermore, managing and rotating these credentials manually is error-prone and inefficient. A misconfigured Batch account without a managed identity can lead to data exfiltration, unauthorized resource modification, and service disruption. Implementing managed identities eliminates the need for storing sensitive credentials within applications, significantly reducing the risk of compromise. Using managed identities simplifies authentication and improves security posture. To mitigate this risk, configure all Azure Batch accounts with a system-assigned or user-assigned managed identity. Regularly review and audit the permissions granted to these identities, ensuring the principle of least privilege is adhered to. For added security, leverage Azure Key Vault to securely store and manage any necessary secrets.

## Remediation

Manual steps: Azure Batch Account - Manual remediation steps: Login to Azure portal. Navigate to 'Batch accounts' Click on the reported Batch account Select 'Identity' under 'Settings' from left panel Configure either 'System assigned' or 'User assigned' identity Click on 'Save'
