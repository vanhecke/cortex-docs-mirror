# Azure Function App doesn't use HTTP 2.0
Sev: Informational
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AZURE_APP_SERVICE
Clouds: AZURE
FID: 60000535
FType: Azure Function App doesn't use HTTP 2.0
GenFinding: yes
Tactic: TA0009 (TA0009)
Tech: T1530 (T1530)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/azure-function-app-doesn-t-use-http-2-0

## Description

Azure Function Apps not utilizing HTTP 2.0 present a security risk by potentially hindering performance and increasing vulnerability to attacks. Azure Function Apps rely on HTTP for communication. Using HTTP 1.1 instead of HTTP 2.0 leaves the application susceptible to performance bottlenecks due to head-of-line blocking and inefficient data transfer. Attackers could exploit these inefficiencies to launch denial-of-service attacks or other exploits targeting slow response times. The impact of this misconfiguration is reduced performance and increased susceptibility to attacks. HTTP 2.0 offers improvements in speed and efficiency, mitigating these risks. Implementing HTTP 2.0 enhances the application's resilience and reduces the attack surface. To remediate this, ensure all Azure Function Apps are configured to use HTTP 2.0. Update the application's configuration settings accordingly. Regularly review and update the configuration of all Function Apps to maintain optimal security and performance.

## Remediation

Manual steps: Azure App Service - Manual remediation steps: Log in to the Azure portal Navigate to Function App Click on the reported Function App Under Setting section, Click on 'Configuration' Under 'General Settings' tab, In 'Platform settings', Set 'HTTP version' to '2.0' Click on 'Save' If Function App Hosted in Linux using Consumption (Serverless) Plan follow below steps Azure CLI Command - "az functionapp config set --http20-enable true --name MyFunctionApp --resource-group MyResourceGroup"
