# Azure App Service Web app client certificate is disabled
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AZURE_APP_SERVICE
Clouds: AZURE
FID: 60000296
FType: Azure App Service Web app client certificate is disabled
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1685 (T1685)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/azure-app-service-web-app-client-certificate-is-disabled

## Description

Azure App Service web apps lacking client certificate authentication are susceptible to unauthorized access. Disabling client certificate authentication exposes the web application to attacks from untrusted IP addresses and potential data breaches. Azure App Service's client certificate setting allows administrators to enforce mutual TLS authentication. Without this setting enabled, any client can access the web application, bypassing authentication and authorization mechanisms. This significantly increases the risk of unauthorized access, data exfiltration, and application compromise. A misconfiguration allowing unrestricted access can lead to data breaches, service disruptions, and significant financial losses. Implementing client certificate authentication ensures only authorized clients with valid certificates can access the application, significantly reducing the attack surface and mitigating the risk of unauthorized access. To remediate, enable client certificate authentication in the Azure App Service configuration. Specify allowed client certificates, ensuring only trusted entities can access the web application. Regularly review and update the allowed certificates list to maintain security posture. Monitor access logs for suspicious activity.

## Remediation

Manual steps: Azure App Service - Manual remediation steps: Log in to the Azure portal Navigate to App Services Click on the reported App Under Setting section, Click on 'Configuration' Under 'General Settings' tab, In 'Incoming client certificates', Set 'Client certificate mode' to 'Require' Click on 'Save' Note: App Services with Free sku plan is ideal for testing applications in a managed Azure environment. For Free sku plan client certificates option is not supported. We recomended to upgrade such reported app service as per your requirement apart from free sku plan.
