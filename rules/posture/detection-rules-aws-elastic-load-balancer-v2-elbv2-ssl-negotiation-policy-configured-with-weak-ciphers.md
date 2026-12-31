# AWS Elastic Load Balancer v2 (ELBv2) SSL negotiation policy configured with weak ciphers
Sev: Low
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AWS_LOAD_BALANCER
Clouds: AWS
FID: 60000491
FType: AWS Elastic Load Balancer v2 (ELBv2) SSL negotiation policy configured with weak ciphers
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1600 (T1600)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-elastic-load-balancer-v2-elbv2-ssl-negotiation-policy-configured-with-weak-ciphers

## Description

Elastic Load Balancers v2 (ELBv2) configured with weak SSL cipher suites are vulnerable to man-in-the-middle attacks and data breaches. AWS ELBv2 uses SSL/TLS protocols for secure communication. Incorrectly configured SSL negotiation policies, employing weak ciphers, allow attackers to decrypt traffic, intercept sensitive data, or perform session hijacking. This misconfiguration exposes applications and data to various threats. The impact of this misconfiguration includes data breaches, loss of sensitive information, and reputational damage. Using strong ciphers is crucial for maintaining data confidentiality and integrity, protecting against various attacks, and ensuring compliance with security standards. To mitigate this, ensure your ELBv2 instances use only strong and up-to-date cipher suites as recommended by AWS. Regularly review and update your SSL/TLS configurations, adhering to AWS best practices. Prioritize ciphers with perfect forward secrecy and strong key exchange algorithms.

## Remediation

Manual steps: AWS Load Balancer - Manual remediation steps: Log in to the AWS console In the console, select the specific region from the region drop-down on the top right corner, for which the alert is generated Go to the EC2 Dashboard, and select 'Load Balancers' Click on the reported Load Balancer On the 'Listeners' tab, Choose the 'HTTPS' or 'SSL' rule; Click on 'Manage Listeners', Change 'Security policy' to other than 'ELBSecurityPolicy-TLS-1-0-2015-04' as it contains DES-CBC3-SHA cipher, which is a weak cipher. Click on 'Update' to save your changes.
