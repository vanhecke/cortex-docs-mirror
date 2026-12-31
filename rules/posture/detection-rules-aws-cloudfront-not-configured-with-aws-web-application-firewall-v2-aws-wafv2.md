# AWS CloudFront not configured with AWS Web Application Firewall v2 (AWS WAFv2)
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: CLOUDFRONT_DISTRIBUTION
Clouds: AWS
FID: 60000641
FType: AWS CloudFront not configured with AWS Web Application Firewall v2 (AWS WAFv2)
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1686.001 (T1686.001)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-cloudfront-not-configured-with-aws-web-application-firewall-v2-aws-wafv2

## Description

AWS CloudFront distributions lacking AWS WAFv2 protection are susceptible to various web application attacks. This misconfiguration exposes web applications to common threats like SQL injection, cross-site scripting (XSS), and denial-of-service (DoS) attacks. CloudFront, a content delivery network (CDN), serves content globally, but without WAFv2, it lacks a crucial layer of security against malicious traffic. Malicious actors can exploit this lack of protection to compromise applications, steal data, or disrupt services. Failing to implement WAFv2 increases the attack surface and compromises the security posture of web applications. The impact of this misconfiguration includes data breaches, application downtime, reputational damage, and financial losses. Implementing WAFv2 is a crucial best practice because it provides a robust security layer for filtering malicious requests before they reach the origin server. This proactive approach minimizes the risk of successful attacks. To mitigate this, ensure every CloudFront distribution is configured with a WAFv2 web ACL. Define rules within the web ACL to block suspicious traffic based on criteria such as IP addresses, HTTP methods, or request content. Regularly review and update WAFv2 rules to address emerging threats and maintain effective protection.

## Remediation

Manual steps: Cloudfront Distribution - Manual remediation steps: Sign in to the AWS console Go to the CloudFront Distributions Dashboard Click on the reported web distribution On 'Security' tab, click on 'Manage security protections' under 'Security - Web Application Firewall (WAF)' Select 'Enable security protections' under 'Web Application Firewall (WAF)' If you have web ACLs configured, choose 'Use existing WAF configuration' Complete the required fields and click on 'Save changes'
