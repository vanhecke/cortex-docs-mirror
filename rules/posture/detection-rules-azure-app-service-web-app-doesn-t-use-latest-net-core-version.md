# Azure App Service Web app doesn't use latest .Net Core version
Sev: Informational
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AZURE_APP_SERVICE
Clouds: AZURE
FID: 60000301
FType: Azure App Service Web app doesn't use latest .Net Core version
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1685 (T1685)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/azure-app-service-web-app-doesn-t-use-latest-net-core-version

## Description

Azure App Service Web Apps running outdated .NET Core versions present a significant security risk. Outdated versions lack the latest security patches, making them vulnerable to known exploits. The .NET Core runtime version within an Azure App Service Web App dictates the application's security posture. Using older versions exposes the application to potential attacks due to unpatched vulnerabilities. Attackers could exploit these vulnerabilities to gain unauthorized access, leading to data breaches or service disruptions. Failure to update to the latest .NET Core version exposes the application to known vulnerabilities, potentially resulting in data breaches, application compromise, and significant financial losses. Employing the latest version ensures access to critical security updates and mitigates risks associated with unpatched software. To remediate this misconfiguration, update all Azure App Service Web Apps to the latest stable .NET Core version. Regularly check for and apply updates to maintain a secure environment. Implement automated patching processes to streamline updates and minimize exposure.

## Remediation

Manual steps: Azure App Service - Manual remediation steps: Log in to the Azure Portal Navigate to 'App Services' dashboard Select the reported web app service Under 'Settings' section, Click on 'Configuration' Click on 'General settings' tab, Ensure that Stack is set to .NET and Minor version is set to latest version. Click on 'Save'
