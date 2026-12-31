# AWS API Gateway REST API not configured with AWS Web Application Firewall v2 (AWS WAFv2)
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AMAZON_API_GATEWAY_REST_API_STAGE
Clouds: AWS
FID: 60000640
FType: AWS API Gateway REST API not configured with AWS Web Application Firewall v2 (AWS WAFv2)
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1686.001 (T1686.001)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-api-gateway-rest-api-not-configured-with-aws-web-application-firewall-v2-aws-wafv2

## Description

AWS API Gateway REST APIs lacking AWS WAFv2 protection are vulnerable to various application layer attacks. This misconfiguration exposes APIs to malicious traffic, potentially leading to data breaches, service disruptions, or unauthorized access. AWS API Gateway allows developers to create and manage RESTful APIs. However, without AWS WAFv2 enabled, these APIs are unprotected against common web attacks like SQL injection, cross-site scripting (XSS), and denial-of-service (DoS) attempts. Malicious actors can exploit these vulnerabilities to gain unauthorized access, manipulate data, or disrupt service availability. The impact of this misconfiguration can range from minor service interruptions to significant data breaches and financial losses. Implementing AWS WAFv2 is crucial for protecting APIs from malicious traffic. Its proactive defense mechanisms significantly reduce the risk of exploitation and maintain the integrity and availability of the API. To mitigate this risk, ensure that all AWS API Gateway REST APIs are configured with AWS WAFv2. Define appropriate rules and criteria within the WAF web ACL to block malicious requests effectively. Regularly review and update these rules to adapt to evolving threat landscapes.

## Remediation

Manual steps: Amazon API Gateway REST API Stage - Manual remediation steps: Log in to the AWS console Make sure your the reported API Gateway REST API requires WAF based on your requirement and Note down the API Gateway REST API name Follow steps given in below URL to associate API Gateway REST API to WAF Web ACL , https://docs.aws.amazon.com/waf/latest/developerguide/web-acl-associating-aws-resource.html
