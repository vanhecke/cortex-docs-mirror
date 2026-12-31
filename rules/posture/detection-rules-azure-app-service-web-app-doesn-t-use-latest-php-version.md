# Azure App Service Web app doesn't use latest PHP version
Sev: Informational
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AZURE_APP_SERVICE
Clouds: AZURE
FID: 60000300
FType: Azure App Service Web app doesn't use latest PHP version
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1685 (T1685)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/azure-app-service-web-app-doesn-t-use-latest-php-version

## Description

Azure App Service Web Apps running outdated PHP versions pose a significant security risk. Outdated PHP versions may contain known vulnerabilities, making the application susceptible to exploits. Azure App Services provide the ability to specify the PHP version used by a Web App. Failing to utilize the latest version leaves the application vulnerable to known exploits targeting older, unpatched versions. Attackers could leverage these vulnerabilities to gain unauthorized access, steal data, or disrupt service. The impact of this misconfiguration could range from data breaches and service disruptions to complete application compromise. Using the latest PHP version ensures access to critical security patches, minimizing the risk of exploitation and enhancing the overall security posture. To mitigate this risk, ensure all Azure App Service Web Apps are configured to use the latest stable PHP version. Regularly check for and apply updates. Implement automated processes for updating PHP versions to minimize downtime and maintain a secure environment.

## Remediation

Manual steps: Azure App Service - Manual remediation steps: Log in to the Azure Portal Navigate to 'App Services' dashboard Select the reported web app service Under 'Settings' section, Click on 'Configuration' Click on 'General settings' tab, Ensure that Stack is set to PHP and Minor version is set to latest version. Click on 'Save'
