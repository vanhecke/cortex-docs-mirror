# Azure Function App doesn't have a Managed Service Identity
Sev: Low
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AZURE_APP_SERVICE
Clouds: AZURE
FID: 60000537
FType: Azure Function App doesn't have a Managed Service Identity
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/azure-function-app-doesn-t-have-a-managed-service-identity

## Description

Azure Function App lacking a Managed Service Identity (MSI) present a significant security risk. Function Apps without an MSI rely on secrets embedded within connection strings, increasing the likelihood of credential exposure and unauthorized access. Azure Function Apps utilize Managed Service Identities to authenticate with other Azure services. Without an MSI, applications must use secrets stored directly within the application configuration, exposing sensitive information to potential compromise if the application is breached. This misconfiguration could allow attackers to gain unauthorized access to connected resources. The impact of this misconfiguration includes potential data breaches, unauthorized access to sensitive resources, and compromised application functionality. Implementing MSIs enhances security by removing the need for secrets, limiting the attack surface, and simplifying identity and access management. To mitigate this, ensure all Azure Function Apps are configured with a System-Assigned Managed Service Identity. Regularly review and update access controls associated with the MSI. This eliminates the need for application secrets, minimizing the risk of exposure and enhancing overall security posture.

## Remediation

Log in to the Azure portal Navigate to Function App Click on the reported Function App Under Setting section, Click on 'Identity' Configure either 'System-assigned' or 'User-assigned' managed identity based on your requirement. Click on 'Save'
