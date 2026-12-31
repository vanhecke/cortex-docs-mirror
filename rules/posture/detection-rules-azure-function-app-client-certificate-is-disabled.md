# Azure Function App client certificate is disabled
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AZURE_APP_SERVICE
Clouds: AZURE
FID: 60000538
FType: Azure Function App client certificate is disabled
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/azure-function-app-client-certificate-is-disabled

## Description

Azure Function Apps lacking client certificate configuration are vulnerable to unauthorized access. Disabling client certificate authentication removes a crucial layer of security, exposing the application to potential attacks from untrusted sources. Azure Function Apps rely on secure communication protocols. Without client certificate enforcement, any entity can potentially access the application, bypassing authentication and authorization mechanisms. This exposes the application to various attacks, including data breaches, unauthorized code execution, and denial-of-service attacks originating from untrusted IPs. The impact of this misconfiguration could range from data exfiltration and application compromise to significant service disruptions. Implementing client certificate authentication ensures that only authenticated clients with valid certificates can access the function app, mitigating these risks and strengthening overall security posture. To remediate, enable client certificate authentication on all Azure Function Apps. Configure the function app to require client certificates for all incoming requests. Regularly review and update the list of trusted certificates to maintain a strong security posture and prevent unauthorized access.

## Remediation

Log in to the Azure portal Navigate to Function App Click on the reported Function App Under Setting section, Click on 'Configuration' Under 'General Settings' tab, In 'Incoming client certificates', Set 'Client certificate mode' to Require Click on 'Save' If Function App Hosted in Linux using Consumption (Serverless) Plan follow below steps Azure CLI Command - "az functionapp update --set clientCertEnabled=true --name MyFunctionApp --resource-group MyResourceGroup"
