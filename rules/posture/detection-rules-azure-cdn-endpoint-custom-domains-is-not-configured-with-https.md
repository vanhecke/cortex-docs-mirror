# Azure CDN Endpoint Custom domains is not configured with HTTPS
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AZURE_CDN_ENDPOINT
Clouds: AZURE
FID: 60000532
FType: Azure CDN Endpoint Custom domains is not configured with HTTPS
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/azure-cdn-endpoint-custom-domains-is-not-configured-with-https

## Description

Azure CDN endpoints using custom domains without HTTPS are susceptible to man-in-the-middle attacks and data breaches. Sensitive data transmitted to and from these endpoints is exposed during transit, lacking the encryption provided by HTTPS. Azure CDN's custom domain configuration allows users to map their own domains to CDN endpoints. The absence of HTTPS ('https') on these endpoints disables TLS/SSL encryption, leaving data vulnerable to interception and modification by malicious actors. Attackers can easily eavesdrop on communications, steal sensitive information, or inject malicious content. The impact of this misconfiguration is the exposure of sensitive data transmitted to and from your web application via the CDN. This exposes your organization to data breaches, reputational damage, and potential regulatory fines. Implementing HTTPS ensures data confidentiality and integrity. To mitigate this risk, configure HTTPS on all Azure CDN endpoints using custom domains. Ensure that you have valid SSL certificates installed and properly configured for your custom domains. Regularly review and update your certificates to avoid expiration.

## Remediation

Log in to Azure Portal Go to 'CDN profiles' Choose the reported each 'CDN Endpoints' under each 'CDN profiles' Under 'Settings' section, Click on 'Custom domains' Select the 'Custom domain' for which you need to enable HTTPS Under 'Configure' select 'On' for 'Custom domain HTTPS' Select 'Certificate management type' and 'Minimum TLS version' Click on 'Save'
