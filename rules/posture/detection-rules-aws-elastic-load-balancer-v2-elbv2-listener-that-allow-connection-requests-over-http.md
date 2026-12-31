# AWS Elastic Load Balancer v2 (ELBv2) listener that allow connection requests over HTTP
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AWS_LOAD_BALANCER
Clouds: AWS
FID: 60000244
FType: AWS Elastic Load Balancer v2 (ELBv2) listener that allow connection requests over HTTP
GenFinding: yes
Tactic: TA0009 (TA0009)
Tech: T1530 (T1530)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-elastic-load-balancer-v2-elbv2-listener-that-allow-connection-requests-over-http

## Description

Unencrypted communication via HTTP on AWS Elastic Load Balancer v2 (ELBv2) listeners presents a significant security risk. These listeners lack the encryption provided by HTTPS, making them vulnerable to eavesdropping and man-in-the-middle attacks. Sensitive data transmitted over HTTP can be intercepted by malicious actors. Elastic Load Balancers route traffic to backend instances. Configuring an ELBv2 listener to accept HTTP connections exposes all traffic to potential interception. Attackers can exploit this misconfiguration to steal credentials, session cookies, or other sensitive information. Failure to enforce HTTPS leaves applications and data vulnerable to various attacks. The impact of this misconfiguration includes data breaches, unauthorized access to applications and services, and reputational damage. Enforcing HTTPS ensures data confidentiality and integrity. It protects against data breaches and improves the overall security posture of the application. To mitigate this risk, configure all ELBv2 listeners to only accept HTTPS connections. Redirect HTTP traffic to HTTPS using appropriate redirects. Regularly review and update your ELBv2 listener configurations to ensure they are secured and adhere to best practices. Implement robust logging and monitoring to detect and respond to any potential security incidents.

## Remediation

Manual steps: AWS Load Balancer - Manual remediation steps: To update the listener protocol to HTTPS, perform the following actions, Sign in to the AWS console Select the region, from the region drop-down, in which the alert is generated Navigate to EC2 dashboard In the left navigation pane, scroll down and click on 'Load Balancers' under 'Load Balancing' section. Click on the name of the load balancer that is reported. Click on 'Listeners and rules' tab Select the Listener rule that uses HTTP and click on the 'Edit listener' under 'Manage listener'. Select 'HTTPS' in the 'Protocol' under 'Listener details' section, Choose appropriate Default action, Security policy and Default SSL certificate parameters as per your requirement. Click on 'Save Changes'
