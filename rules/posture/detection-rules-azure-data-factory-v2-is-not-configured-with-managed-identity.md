# Azure Data Factory (V2) is not configured with managed identity
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AZURE_DATA_FACTORY_V2
Clouds: AZURE
FID: 60000700
FType: Azure Data Factory (V2) is not configured with managed identity
GenFinding: yes
Tactic: TA0006 (TA0006)
Tech: T1552 (T1552)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/azure-data-factory-v2-is-not-configured-with-managed-identity

## Description

Azure Data Factory (V2) instances lacking managed identities present a significant security risk. Data factories without managed identities rely on secrets embedded within code for authentication, increasing the risk of credential exposure and unauthorized access. Azure Data Factory (V2) uses managed identities to authenticate with other Azure services. Without a managed identity, developers must hardcode credentials, creating a larger attack surface. Compromised credentials could grant attackers full access to the data factory and its connected resources, enabling data breaches or malicious data manipulation. The impact of this misconfiguration includes potential data breaches, unauthorized data modifications, and service disruptions. Using managed identities eliminates the need for secret management, reducing the risk of credential compromise and improving overall security posture. This best practice aligns with the principle of least privilege and reduces the attack surface. To remediate, configure a system or user-assigned managed identity for each Azure Data Factory (V2) instance. Ensure the identity is granted only the necessary permissions to access required Azure services. Regularly review and revoke unnecessary access to minimize the blast radius of any potential compromise.

## Remediation

Manual steps: Azure Data Factory V2 - Manual remediation steps: Login to Azure portal. Navigate to 'Data factories' Click on the reported Data factory Select 'Managed identities' under 'Settings' from left panel Configure either 'System assigned' or 'User assigned' identity For more on Data factories managed identities refer https://docs.microsoft.com/en-gb/azure/data-factory/data-factory-service-identity?tabs=data-factory Click on 'Save'
