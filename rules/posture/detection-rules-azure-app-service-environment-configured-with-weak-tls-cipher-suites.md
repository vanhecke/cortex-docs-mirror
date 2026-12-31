# Azure App Service Environment configured with weak TLS cipher suites
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AZURE_APP_SERVICE_ENVIRONMENT
Clouds: AZURE
FID: 60000887
FType: Azure App Service Environment configured with weak TLS cipher suites
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/azure-app-service-environment-configured-with-weak-tls-cipher-suites

## Description

Azure App Service Environments configured with weak TLS cipher suites expose sensitive data to attackers. Using outdated or weak cipher suites allows eavesdropping and decryption of communications, leading to data breaches and compliance violations. App Service Environments provide isolated hosting for web applications and APIs. A misconfiguration involving weak TLS cipher suites weakens the security of these environments, potentially enabling unauthorized access. Attackers can exploit these weaknesses to intercept and decrypt data transmitted between clients and the App Service Environment. The impact of this misconfiguration includes data breaches, unauthorized access to sensitive information, and potential regulatory non-compliance. Strong cipher suites provide robust encryption, protecting data in transit and preventing unauthorized access. Employing strong cipher suites is crucial for maintaining the confidentiality and integrity of data within the App Service Environment. To mitigate this risk, configure Azure App Service Environments to use strong TLS cipher suites such as TLS_ECDHE_RSA_WITH_AES_256_GCM_SHA384 and TLS_ECDHE_RSA_WITH_AES_128_GCM_SHA256. Regularly review and update cipher suite configurations to ensure they align with current security best practices and industry standards.

## Remediation

Refer to the documentation: https://learn.microsoft.com/en-us/azure/app-service/environment/app-service-app-service-environment-custom-settings
