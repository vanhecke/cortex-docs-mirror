# AWS Elastic Load Balancer (Classic) SSL negotiation policy configured with vulnerable SSL protocol
Sev: Low
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AWS_CLASSIC_LOAD_BALANCER
Clouds: AWS
FID: 60000208
FType: AWS Elastic Load Balancer (Classic) SSL negotiation policy configured with vulnerable SSL protocol
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1600 (T1600)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-elastic-load-balancer-classic-ssl-negotiation-policy-configured-with-vulnerable-ssl-protocol

## Description

AWS Elastic Load Balancers (Classic) configured with outdated SSL negotiation policies pose a significant security risk. These older protocols are susceptible to known exploits, allowing attackers to intercept or manipulate data transmitted between clients and the load balancer. The Elastic Load Balancer's SSL negotiation policy dictates which SSL/TLS protocols are permitted for secure communication. Using outdated protocols like SSLv3 or TLSv1.0 exposes the load balancer and its associated resources to man-in-the-middle attacks, session hijacking, and data breaches. Failure to adhere to best practices leaves sensitive data vulnerable to unauthorized access. Exploiting this misconfiguration can lead to a complete compromise of the applications hosted behind the load balancer, resulting in data theft, service disruption, and reputational damage. The impact extends to all systems and data accessible through the vulnerable load balancer. Employing modern, secure protocols is crucial for maintaining data integrity and confidentiality. To mitigate this risk, immediately update the Elastic Load Balancer (Classic) SSL negotiation policy to support only strong, modern TLS protocols like TLS 1.2 or higher. Regularly review and update the policy to incorporate the latest security recommendations. Disable or remove support for outdated and insecure protocols entirely.

## Remediation

Manual steps: AWS Classic Load Balancer - Manual remediation steps: Sign into the AWS console In the console, select the specific region from region drop down on the top right corner, for which the alert is generated Navigate to EC2 Dashboard Click on 'Load Balancers' (Left Panel) Click on the reported Load Balancer On 'Listeners' tab, Click on 'Edit' button On 'Edit Listeners' popup for rule 'HTTPS/SSL', If your cipher is 'Predefined Security Policy', change 'Cipher' to 'ELBSecurityPolicy-TLS-1-2-2017-01 or latest' OR If your cipher is 'Custom Security Policy', Choose 'Protocol-TLSv1.2' only on 'SSL Protocols' section Click on 'Save'
