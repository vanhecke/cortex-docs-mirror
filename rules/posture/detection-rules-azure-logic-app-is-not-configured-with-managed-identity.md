# Azure Logic app is not configured with managed identity
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AZURE_APP_SERVICE
Clouds: AZURE
FID: 60000937
FType: Azure Logic app is not configured with managed identity
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1685.002 (T1685.002)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/azure-logic-app-is-not-configured-with-managed-identity

## Description

Azure Logic Apps lacking managed identities present a significant security risk. Unauthorized access or data breaches are possible if credentials are hardcoded within the application. Azure Logic Apps rely on authentication to access other Azure services. Hardcoded credentials embedded within the Logic App code increase the risk of compromise if the application is exploited. Attackers gaining access to these credentials could potentially gain unauthorized access to sensitive resources. A misconfiguration resulting in unmanaged identities for Azure Logic Apps exposes sensitive credentials, leading to potential data breaches and unauthorized access to connected resources. Using managed identities enhances security by eliminating the need to store sensitive credentials within the application code. To mitigate this, ensure all Azure Logic Apps utilize managed identities. This removes the need for secret management and reduces the attack surface by eliminating hardcoded credentials. Regularly review and update Logic App configurations to maintain a secure environment.

## Remediation

Manual steps: Azure App Service - Manual remediation steps: Log in to Azure portal Navigate to Logic apps Click on the reported Logic app Under 'Setting' section, click on 'Identity' Configure either 'System assigned' or 'User assigned' managed identity based on your requirement. Click on 'Save'
