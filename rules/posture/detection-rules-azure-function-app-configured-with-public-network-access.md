# Azure Function app configured with public network access
Sev: High
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AZURE_APP_SERVICE
Clouds: AZURE
FID: 60000811
FType: Azure Function app configured with public network access
GenFinding: yes
Tactic: TA0001 (TA0001)
Tech: T1648 (T1648)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/azure-function-app-configured-with-public-network-access

## Description

Azure Function apps configured with public network access allows unauthorized access, enabling attackers to exploit misconfigurations and compromise the application. Function apps should only be accessible through controlled networks. Azure Functions, by default, can be configured with public network access. This setting exposes the function app directly to the internet, increasing the attack surface. Untrusted IPs can directly interact with the function app, leading to potential data breaches, unauthorized code execution, or denial-of-service attacks. The impact of this misconfiguration is significant, ranging from data exfiltration and service disruption to complete application compromise. Restricting access to authorized entities only, via private endpoints, minimizes the risk of exploitation and improves overall security posture. To mitigate this risk, ensure Azure Function apps are configured with private endpoints, limiting access to trusted networks. Regularly review network configurations and disable public access unless explicitly required. Implement robust authentication and authorization mechanisms for further protection.

## Remediation

Manual steps: Azure App Service - Manual remediation steps: To restrict App Service access, follow the below URL: https://learn.microsoft.com/en-us/azure/app-service/app-service-ip-restrictions
