# Azure Application Gateway does not have the Web application firewall (WAF) enabled
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AZURE_APPLICATION_GATEWAY
Clouds: AZURE
FID: 60000235
FType: Azure Application Gateway does not have the Web application firewall (WAF) enabled
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1685 (T1685)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/azure-application-gateway-does-not-have-the-web-application-firewall-waf-enabled

## Description

Azure Application Gateways lacking Web Application Firewall (WAF) enablement pose a significant security risk. Untrusted IP addresses can directly access web applications, bypassing crucial security controls. Application Gateways route traffic to backend web applications. Disabling WAF removes a critical layer of protection against common web application attacks such as SQL injection, cross-site scripting (XSS), and cross-site request forgery (CSRF). This misconfiguration exposes applications to exploitation, potentially leading to data breaches, service disruptions, and unauthorized access. The impact of this misconfiguration includes compromised applications, data exfiltration, and reputational damage. Enabling WAF provides a robust defense mechanism, mitigating these risks by filtering malicious traffic before it reaches the applications. A proactive approach is crucial for maintaining the security posture of web applications. To remediate this, explicitly enable WAF on all Azure Application Gateways. Regularly review and update WAF rules to address evolving threats. Implement robust logging and monitoring to detect and respond to suspicious activity.

## Remediation

Manual steps: Azure Application Gateway - Manual remediation steps: Log in to the Azure portal Select 'Application gateways', and select the application gateway you need to modify Select 'Web application firewall' under 'Settings' Change the 'Tier' to 'WAF V2' and 'WAF status' to 'Enabled' 'Save' your changes
