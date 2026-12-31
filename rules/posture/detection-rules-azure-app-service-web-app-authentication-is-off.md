# Azure App Service Web app authentication is off
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AZURE_APP_SERVICE
Clouds: AZURE
FID: 60000294
FType: Azure App Service Web app authentication is off
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/azure-app-service-web-app-authentication-is-off

## Description

Azure App Service web apps lacking authentication are susceptible to unauthorized access. This misconfiguration exposes the application to various attacks. App Service authentication provides a crucial security layer by controlling access to web applications. Disabling it allows unauthenticated users to access sensitive data and functionalities, potentially leading to data breaches, application compromise, and unauthorized modifications. Untrusted IP addresses can easily exploit this weakness. The impact of this misconfiguration includes data leakage, application manipulation, and service disruption. Implementing strong authentication mechanisms prevents unauthorized access, protecting data integrity and application availability. This best practice ensures only legitimate users can interact with the web application. To mitigate this risk, enable authentication on all Azure App Service web apps. Configure authentication to utilize appropriate identity providers, such as Azure Active Directory, enforcing strong password policies and multi-factor authentication where possible. Regularly review and update authentication settings to maintain security posture.

## Remediation

Log in to the Azure portal Navigate to App Services Click on the reported App Under the Setting section, Click on 'Authentication / Authorization' In case the Identity Provider is not configured: https://learn.microsoft.com/en-gb/azure/app-service/overview-authentication-authorization#identity-providers In case the identity Provider is configured and disabled: Edit Authentication Settings Set 'App Service Authentication' to 'Enabled' Choose other parameters as per your requirement and Click on 'Save'
