# Azure Spring Cloud app end-to-end TLS is disabled
Sev: High
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AZURE_SPRING_CLOUD_APP
Clouds: AZURE
FID: 60000662
FType: Azure Spring Cloud app end-to-end TLS is disabled
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/azure-spring-cloud-app-end-to-end-tls-is-disabled

## Description

Azure Spring Cloud applications without end-to-end TLS encryption are vulnerable to eavesdropping and data breaches. Disabling this crucial security feature exposes all communication between the ingress controller and the applications to potential interception. Azure Spring Cloud's end-to-end TLS setting secures communication by encrypting traffic. Failure to enable this setting leaves applications susceptible to man-in-the-middle attacks, data exfiltration, and unauthorized access. Attackers could intercept sensitive data transmitted between components. The impact of this misconfiguration includes compromised application data, potential data breaches, and a violation of data privacy regulations. Enabling end-to-end TLS is critical for maintaining the confidentiality and integrity of data within the Azure Spring Cloud environment. This best practice protects against various attack vectors. To mitigate this risk, ensure end-to-end TLS is enabled for all Azure Spring Cloud applications. Configure a trusted certificate from a key vault to secure the communication channel between the ingress controller and applications. Regularly review and update certificates to maintain optimal security.

## Remediation

Log in to Azure Portal Go to Azure Spring Cloud dashboard Choose Azure Spring Cloud service for which Azure Spring Cloud app is reported Under the 'Settings', click on 'Apps' Click on reported Azure Spring Cloud app Under the 'Settings', click on 'Ingress-to-app TLS' Set 'Yes' to 'Ingress-to-app TLS'
