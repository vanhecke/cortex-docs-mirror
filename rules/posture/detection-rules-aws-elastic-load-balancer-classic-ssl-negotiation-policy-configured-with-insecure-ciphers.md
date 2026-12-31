# AWS Elastic Load Balancer (Classic) SSL negotiation policy configured with insecure ciphers
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AWS_CLASSIC_LOAD_BALANCER
Clouds: AWS
FID: 60000215
FType: AWS Elastic Load Balancer (Classic) SSL negotiation policy configured with insecure ciphers
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1600 (T1600)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-elastic-load-balancer-classic-ssl-negotiation-policy-configured-with-insecure-ciphers

## Description

AWS Classic Elastic Load Balancers configured with SSL negotiation policies containing insecure ciphers present a significant security risk. These outdated ciphers are vulnerable to known exploits, allowing attackers to decrypt sensitive data transmitted through the load balancer. Elastic Load Balancers (Classic) use SSL/TLS protocols to encrypt traffic. However, using outdated or weak ciphers in the SSL negotiation policy weakens this encryption, making it easier for attackers to intercept and decrypt data. This could lead to data breaches, unauthorized access to applications and services, and significant financial losses. A misconfiguration allowing the use of insecure ciphers exposes sensitive data transmitted through the load balancer to eavesdropping and man-in-the-middle attacks. Implementing strong cipher suites ensures data confidentiality and integrity, protecting against unauthorized access and data breaches. This is critical for maintaining the security and trust of applications and services. To mitigate this risk, update the SSL negotiation policy on all Classic Elastic Load Balancers to utilize only strong and secure ciphers as recommended by AWS. Regularly review and update the cipher suite to incorporate the latest security best practices and address newly discovered vulnerabilities. Prioritize the use of modern TLS versions and avoid outdated protocols.

## Remediation

Manual steps: AWS Classic Load Balancer - Manual remediation steps: Sign in to the AWS console In the console, select the specific region from region drop down on the top right corner, for which the alert is generated Go to the EC2 Dashboard, and select 'Load Balancers' Click on the reported Load Balancer On 'Listeners' tab, Change the cipher for the 'HTTPS/SSL' rule For a 'Predefined Security Policy', change 'Cipher' to 'ELBSecurityPolicy-TLS‌-1-2-2017-01' or latest For a 'Custom Security Policy', select from the secure ciphers as recommended in the below AWS link: https://docs.aws.amazon.com/elasticloadbalancing/latest/classic/elb-ssl-security-policy.html 'Save' your changes
