# Azure Logic app does not redirect HTTP requests to HTTPS
Sev: High
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AZURE_APP_SERVICE
Clouds: AZURE
FID: 60000935
FType: Azure Logic app does not redirect HTTP requests to HTTPS
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1600 (T1600)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/azure-logic-app-does-not-redirect-http-requests-to-https

## Description

Azure Logic Apps accepting HTTP traffic pose a significant security risk, allowing interception and modification of sensitive data transmitted without encryption. Unencrypted communication exposes the application to eavesdropping, man-in-the-middle attacks, and data breaches. Azure Logic Apps, by default, allow inbound connections via HTTP. Failing to redirect HTTP requests to HTTPS leaves the application vulnerable to various attacks, including data exfiltration and unauthorized access. Attackers can intercept sensitive data exchanged between the Logic App and other services or clients. This misconfiguration directly violates fundamental security best practices for data protection. The impact of this misconfiguration includes data breaches, unauthorized access to sensitive information, and potential compliance violations. Enforcing HTTPS ensures data confidentiality and integrity, protecting against unauthorized access and data tampering. This practice aligns with industry standards for secure communication and minimizes the attack surface. Implement HTTPS redirection for all Azure Logic Apps. Configure the Logic App to only accept HTTPS requests, rejecting all HTTP connections. Regularly review and update the Logic App configuration to maintain this security posture and prevent accidental misconfiguration.

## Remediation

Manual steps: Azure App Service - Manual remediation steps: Log in to Azure portal Navigate to Logic apps Click on the reported Logic app Under 'Setting' section, click on 'Configuration' Under 'General settings' tab, Select 'On' radio button for 'HTTPS Only' option. Click on 'Save'
