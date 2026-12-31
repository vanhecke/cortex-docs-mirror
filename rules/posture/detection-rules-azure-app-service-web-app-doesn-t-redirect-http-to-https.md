# Azure App Service Web app doesn't redirect HTTP to HTTPS
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AZURE_APP_SERVICE
Clouds: AZURE
FID: 60000293
FType: Azure App Service Web app doesn't redirect HTTP to HTTPS
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1600 (T1600)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/azure-app-service-web-app-doesn-t-redirect-http-to-https

## Description

Azure App Services configured without HTTP to HTTPS redirection are susceptible to man-in-the-middle attacks and data breaches. Unencrypted HTTP traffic exposes sensitive data transmitted between users and the application, including credentials and personally identifiable information. Azure App Service allows both HTTP and HTTPS access by default. This misconfiguration exposes the web application to eavesdropping and data manipulation by malicious actors. Attackers can intercept unencrypted HTTP requests, potentially stealing sensitive information or injecting malicious code. The impact of this misconfiguration is significant, leading to data breaches, loss of user trust, and potential regulatory fines. Enforcing HTTPS-only traffic protects sensitive data in transit and ensures the integrity and confidentiality of communications. To mitigate this risk, configure the Azure App Service to redirect all HTTP traffic to HTTPS. Ensure that an SSL certificate is properly installed and configured for the web app. Regularly review and update security settings to maintain a secure posture.

## Remediation

Manual steps: Azure App Service - Manual remediation steps: Log in to the Azure portal Navigate to App Services Click on the reported App Under the Settings section, Click on 'Configuration' In 'General Settings', under 'Platform settings' Set 'HTTPS Only' to 'On'
