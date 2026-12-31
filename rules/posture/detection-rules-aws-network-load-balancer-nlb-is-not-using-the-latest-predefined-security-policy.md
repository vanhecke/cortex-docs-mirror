# AWS Network Load Balancer (NLB) is not using the latest predefined security policy
Sev: Low
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AWS_LOAD_BALANCER
Clouds: AWS
FID: 60000501
FType: AWS Network Load Balancer (NLB) is not using the latest predefined security policy
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-network-load-balancer-nlb-is-not-using-the-latest-predefined-security-policy

## Description

AWS Network Load Balancers (NLBs) utilizing outdated security policies are susceptible to various attacks. Outdated ciphers and protocols leave the connection between clients and the load balancer vulnerable to eavesdropping, man-in-the-middle attacks, and data breaches. AWS NLBs rely on security policies to define the accepted protocols and ciphers for secure communication. Using outdated policies exposes the load balancer and its associated resources to known vulnerabilities, potentially leading to unauthorized access and data exfiltration. Attackers can exploit weak ciphers to decrypt traffic, compromising sensitive information. The impact of this misconfiguration includes data breaches, service disruptions, and reputational damage. Employing the latest security policies ensures the use of strong encryption algorithms and secure protocols, minimizing the risk of successful attacks and protecting sensitive data transmitted through the NLB. To mitigate this risk, immediately update all NLBs to utilize the latest predefined security policy within the AWS. Regularly review and update security policies to address newly discovered vulnerabilities and leverage the latest encryption standards. Monitor for any alerts indicating outdated security policy usage.

## Remediation

Log in to the AWS console In the console, select the specific region from the region drop-down on the top right corner, for which the alert is generated Go to the EC2 Dashboard, and select 'Load Balancers' Click on the reported Load Balancer On the 'Listeners' tab, click on ‘Manage listener' button Under Secure listener settings Change 'Security policy', choose the Policy name 'ELBSecurityPolicy-TLS13-1-2-2021-06' Click 'Save changes'
