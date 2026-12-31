# AWS CloudFront web distribution with AWS Web Application Firewall (AWS WAF) service disabled
Sev: Informational
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: CLOUDFRONT_DISTRIBUTION
Clouds: AWS
FID: 60000243
FType: AWS CloudFront web distribution with AWS Web Application Firewall (AWS WAF) service disabled
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1686.001 (T1686.001)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-cloudfront-web-distribution-with-aws-web-application-firewall-aws-waf-service-disabled

## Description

CloudFront web distributions lacking AWS WAF enablement expose applications to various web application attacks. CloudFront acts as a content delivery network, distributing content globally for faster access. AWS WAF is a crucial security layer, filtering malicious traffic before it reaches the origin server. Disabling WAF leaves applications vulnerable to cross-site scripting (XSS), SQL injection, and other application-layer attacks. Attackers can exploit this misconfiguration to steal data, deface websites, or launch further attacks against the infrastructure. The impact of this misconfiguration includes data breaches, service disruptions, and reputational damage. Enabling WAF provides a critical defense-in-depth strategy, mitigating many common web application attacks. Proactive protection is essential for maintaining application security and data integrity. Implement AWS WAF on all CloudFront distributions. Configure a web ACL with appropriate rules to filter malicious traffic. Regularly review and update WAF rules based on threat intelligence and application needs. This layered security approach significantly enhances the protection of your CloudFront resources.

## Remediation

Manual steps: Cloudfront Distribution - Manual remediation steps: Sign in to the AWS console Go to the CloudFront Distributions Dashboard Click on the reported web distribution On 'General' tab, Click on 'Edit' button On 'Edit Distribution' page, Choose a 'AWS WAF Web ACL' from dropdown. Click on 'Yes, Edit'
