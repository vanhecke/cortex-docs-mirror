# Azure App Service Web app doesn't have a Managed Service Identity
Sev: Low
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AZURE_APP_SERVICE
Clouds: AZURE
FID: 60000302
FType: Azure App Service Web app doesn't have a Managed Service Identity
GenFinding: yes
Tactic: TA0006 (TA0006)
Tech: T1552 (T1552)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/azure-app-service-web-app-doesn-t-have-a-managed-service-identity

## Description

Azure App Services lacking a Managed Service Identity (MSI) present a significant security risk. Applications without MSI rely on secrets like connection strings containing credentials, increasing the chance of exposure and unauthorized access. Azure App Services use MSIs to securely authenticate to other Azure services. Without MSI, applications must use and manage their own credentials, increasing the attack surface and vulnerability to compromise if these credentials are leaked or improperly secured. This misconfiguration undermines the principle of least privilege and makes applications susceptible to data breaches. The impact of this misconfiguration includes unauthorized access to sensitive data and resources, potential service disruption, and compliance violations. Implementing MSI removes the need to manage secrets within the application, enhancing security and reducing the risk of credential compromise. This best practice promotes a more secure and robust application environment. To mitigate this, ensure all Azure App Services are configured with a system-assigned Managed Service Identity. Regularly review and audit the application's access permissions and ensure only necessary permissions are granted. Employ a robust secret management solution to store and manage any remaining credentials required.

## Remediation

Manual steps: Azure App Service - Manual remediation steps: To configure managed service identity on your reported App Service, follow the below URL instructions: https://docs.microsoft.com/en-us/azure/app-service/overview-managed-identity
