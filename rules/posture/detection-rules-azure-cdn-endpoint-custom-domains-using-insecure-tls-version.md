# Azure CDN Endpoint Custom domains using insecure TLS version
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AZURE_CDN_ENDPOINT
Clouds: AZURE
FID: 60000533
FType: Azure CDN Endpoint Custom domains using insecure TLS version
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/azure-cdn-endpoint-custom-domains-using-insecure-tls-version

## Description

Azure CDN endpoints configured with custom domains using insecure TLS versions pose a significant security risk. These older protocols are vulnerable to various attacks, including man-in-the-middle attacks and session hijacking, compromising data confidentiality and integrity. The Azure CDN service allows users to map custom domains to their CDN endpoints. A misconfiguration occurs when the endpoint's minimum TLS version is set to a value lower than 1.2. This exposes the communication between the CDN and clients to eavesdropping and data manipulation, potentially leading to data breaches and unauthorized access. The impact of this misconfiguration is substantial; attackers could intercept sensitive data transmitted to and from the CDN, leading to data breaches, reputational damage, and financial losses. Enforcing TLS 1.2 or higher ensures strong encryption, protecting data confidentiality and integrity. To mitigate this risk, configure all Azure CDN endpoint custom domains to use TLS 1.2 or a later, more secure protocol as the minimum TLS version. Regularly audit CDN endpoint configurations to identify and remediate any instances of insecure TLS versions.

## Remediation

Log in to Azure Portal Go to 'CDN profiles' Choose the reported each 'CDN Endpoints' under each 'CDN profiles' Under 'Settings' section, Click on 'Custom domains' Select the 'Custom domain' for which you need to set TLS version Under 'Configure' select 'TLS 1.2' for 'Minimum TLS version' Click on 'Save'
