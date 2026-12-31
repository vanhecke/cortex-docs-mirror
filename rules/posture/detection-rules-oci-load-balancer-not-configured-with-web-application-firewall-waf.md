# OCI Load balancer not configured with Web application firewall (WAF)
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: OCI_NETWORKING_LOAD_BALANCER
Clouds: OCI
FID: 60001469
FType: OCI Load balancer not configured with Web application firewall (WAF)
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/oci-load-balancer-not-configured-with-web-application-firewall-waf

## Description

Oracle Cloud Infrastructure (OCI) Load Balancers lacking Web Application Firewall (WAF) protection are susceptible to various web-based attacks. This misconfiguration exposes applications to threats like SQL injection and cross-site scripting, potentially leading to data breaches and unauthorized access. OCI Load Balancers route traffic to backend instances. A WAF acts as a security layer, inspecting HTTP traffic for malicious patterns before reaching the application. Without a WAF, these attacks can directly target the application, bypassing security controls and compromising sensitive data. The lack of a WAF increases the attack surface and the risk of successful exploitation. The impact of this misconfiguration can range from minor service disruptions to significant data breaches and financial losses. A WAF provides essential protection against common web vulnerabilities, reducing the risk of compromise. Implementing a WAF significantly enhances the security posture of OCI Load Balancers and the applications they serve. To mitigate this risk, configure a WAF for each OCI Load Balancer. Ensure the WAF ruleset is regularly updated to address emerging threats. Regularly review and update the WAF rules to maintain optimal protection. Implement a robust security monitoring strategy to detect and respond to any suspicious activity.

## Remediation

To configure an OCI Load Balancer with a Web Application Firewall (WAF), refer to the following documentation: https://docs.oracle.com/en/learn/oci-waf-flex-lbaas/index.html#introduction
