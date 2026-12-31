# Azure App Service Web app doesn't use latest Python version
Sev: Informational
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AZURE_APP_SERVICE
Clouds: AZURE
FID: 60000299
FType: Azure App Service Web app doesn't use latest Python version
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/azure-app-service-web-app-doesn-t-use-latest-python-version

## Description

Azure App Service web apps running outdated Python versions present a significant security risk. Outdated versions lack critical security patches, increasing the susceptibility to known exploits and vulnerabilities. Azure App Services' Python version is configurable within the application settings. Failing to update to the latest version leaves applications vulnerable to attacks leveraging known vulnerabilities in older Python versions. Attackers could exploit these vulnerabilities for unauthorized access, data breaches, or complete application compromise. The impact of this misconfiguration could range from application malfunction to complete compromise. Using outdated Python versions exposes the web app to known exploits, potentially leading to data breaches, service disruptions, and significant financial losses. Maintaining up-to-date software is crucial for mitigating these risks. To remediate, regularly check for and update the Python version used by your Azure App Service web apps. Leverage automated patching mechanisms whenever possible to streamline the update process and ensure applications consistently utilize the latest, most secure Python version.

## Remediation

Log in to the Azure Portal Navigate to 'App Services' dashboard Select the reported web app service Under 'Settings' section, Click on 'Configuration' Click on 'General settings' tab, Ensure that Stack is set to Python and Minor version is set to latest version. Click on 'Save'
