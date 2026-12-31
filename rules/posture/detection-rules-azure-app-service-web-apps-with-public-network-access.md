# Azure App Service web apps with public network access
Sev: High
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AZURE_APP_SERVICE
Clouds: AZURE
FID: 60000810
FType: Azure App Service web apps with public network access
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/azure-app-service-web-apps-with-public-network-access

## Description

Azure App Service web apps with public network access allows unauthorized access, increasing the risk of exploitation. Publicly accessible web apps expose applications to malicious actors without proper controls. The App Service's network configuration dictates accessibility. Allowing public network access exposes applications to potential attacks like unauthorized access, data breaches, and denial-of-service attacks. Untrusted IPs can easily access the application. Misconfiguration of network settings could lead to data exfiltration, application compromise, and reputational damage. Restricting access ensures only authorized entities can interact with the application, minimizing the attack surface and improving security posture. Implement private endpoints to restrict access to only trusted networks. Regularly review and update network configurations to ensure they align with security best practices. Use network security groups to further filter traffic based on IP addresses or ports.

## Remediation

To restrict App Service network access, follow below URL: https://learn.microsoft.com/en-us/azure/app-service/app-service-ip-restrictions
