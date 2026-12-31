# Azure Function App doesn't redirect HTTP to HTTPS
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AZURE_APP_SERVICE
Clouds: AZURE
FID: 60000536
FType: Azure Function App doesn't redirect HTTP to HTTPS
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1600 (T1600)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/azure-function-app-doesn-t-redirect-http-to-https

## Description

Azure Function Apps accessible via insecure HTTP connections pose a significant security risk. Unencrypted communication exposes sensitive data transmitted to and from the application, making it vulnerable to eavesdropping and man-in-the-middle attacks. Azure Function Apps, by default, allow both HTTP and HTTPS access. However, relying solely on HTTP leaves the application susceptible to data breaches. Attackers can intercept unencrypted traffic, potentially gaining unauthorized access to sensitive information or manipulating application data. This misconfiguration violates security best practices emphasizing secure communication channels. The impact of this misconfiguration is the potential exposure of sensitive data during transit, leading to data breaches, unauthorized access, and reputational damage. Enforcing HTTPS-only access ensures all communication is encrypted, protecting sensitive data and maintaining confidentiality and integrity. This is crucial for maintaining compliance with various data protection regulations. To mitigate this risk, configure your Azure Function App to redirect HTTP traffic to HTTPS. Enable HTTPS by binding a custom SSL certificate to the Function App. Disable HTTP access entirely to eliminate the vulnerability. Regularly review and update the SSL certificate to maintain its validity and security.

## Remediation

Manual steps: Azure App Service - Manual remediation steps: Log in to the Azure portal Navigate to Function App Click on the reported Function App Under Setting section, Click on 'TLS/SSL settings' In 'Protocol Settings', Set 'HTTPS Only' to 'On'
