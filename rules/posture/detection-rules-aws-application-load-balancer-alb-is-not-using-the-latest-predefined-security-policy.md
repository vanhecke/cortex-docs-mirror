# AWS Application Load Balancer (ALB) is not using the latest predefined security policy
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AWS_LOAD_BALANCER
Clouds: AWS
FID: 60000502
FType: AWS Application Load Balancer (ALB) is not using the latest predefined security policy
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1685 (T1685)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-application-load-balancer-alb-is-not-using-the-latest-predefined-security-policy

## Description

AWS Application Load Balancers (ALBs) configured with outdated security policies are vulnerable to attacks exploiting known vulnerabilities in older protocols and ciphers. Application Load Balancers use security policies defining the protocols and ciphers for secure communication. Using outdated policies exposes ALBs to vulnerabilities in older protocols like TLS 1.0 and 1.1, and weak ciphers, potentially allowing eavesdropping, man-in-the-middle attacks, and data breaches. Failure to update to the latest security policy leaves applications exposed to these risks. The impact of this misconfiguration includes data breaches, service disruptions, and reputational damage. Using the latest security policies ensures that only strong and secure protocols and ciphers are used, minimizing the attack surface and protecting sensitive data. Implementing up-to-date security policies is a critical security best practice for mitigating various threats. To remediate this, ensure all ALBs utilize the latest predefined security policy, such as 'ELBSecurityPolicy-TLS13-1-2-Res-2021-06', 'ELBSecurityPolicy-TLS13-1-2-Res-PQ-2025-09' and 'ELBSecurityPolicy-TLS13-1-2-Res-FIPS-PQ-2025-09'. Regularly review and update security policies as newer versions are released to maintain the highest level of security. Automate this process where possible to proactively address new threats. For more details: https://docs.aws.amazon.com/elasticloadbalancing/latest/application/describe-ssl-policies.html

## Remediation

Manual steps: AWS Load Balancer - Manual remediation steps: Log in to the AWS console. In the console, select the specific region from the region drop-down on the top right corner, for which the alert is generated. Go to the EC2 Dashboard, and select 'Load Balancers'. Select the reported Load Balancer. On the 'Listeners and rules' tab, Click 'Protocol:Port' column to open the detail page for the listener. On the 'Details' page, choose 'Actions', Click 'Edit listener'. Under the 'Secure listener settings' section, under 'Security policy', choose the latest recommended security policy. Click 'Save changes'.
