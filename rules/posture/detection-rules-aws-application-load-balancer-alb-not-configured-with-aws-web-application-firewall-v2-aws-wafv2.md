# AWS Application Load Balancer (ALB) not configured with AWS Web Application Firewall v2 (AWS WAFv2)
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AWS_LOAD_BALANCER
Clouds: AWS
FID: 60000548
FType: AWS Application Load Balancer (ALB) not configured with AWS Web Application Firewall v2 (AWS WAFv2)
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1686.001 (T1686.001)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-application-load-balancer-alb-not-configured-with-aws-web-application-firewall-v2-aws-wafv2

## Description

AWS Application Load Balancers (ALBs) lacking AWS Web Application Firewall v2 (WAFv2) protection are susceptible to application-layer attacks. ALBs route traffic to backend instances; without WAFv2, these instances are directly exposed to malicious HTTP/HTTPS requests. Attackers can exploit this misconfiguration to launch various attacks, including SQL injection, cross-site scripting (XSS), and denial-of-service (DoS) attacks, potentially compromising applications and data. The impact of this misconfiguration includes application downtime, data breaches, and significant financial losses. Implementing WAFv2 is crucial as it acts as a robust defense mechanism, filtering malicious traffic before it reaches backend applications. This enhances security posture and minimizes the risk of exploitation. To mitigate this risk, ensure all ALBs are configured with a WAFv2 web ACL. Define rules within the web ACL to block or challenge suspicious requests based on criteria like IP addresses, HTTP headers, and request content. Regularly review and update these rules to adapt to evolving threat landscapes.

## Remediation

Manual steps: AWS Load Balancer - Manual remediation steps: Log in to the AWS console Make sure your the reported Application Load Balancer requires WAF based on your requirement and Note down the load balancer name. Navigate to WAF & Shield dashboard Click on Web ACLs, under AWS WAF section from left panel If Web ACL is not created; create a new Web ACL and add reported Application Load Balancer to Associated AWS resources. If you have Web ACL already created; Click on Web ACL and add your reported Application Load Balancer to Associated AWS resources.
