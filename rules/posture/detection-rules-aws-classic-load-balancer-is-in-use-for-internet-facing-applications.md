# AWS Classic Load Balancer is in use for internet-facing applications
Sev: Informational
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AWS_CLASSIC_LOAD_BALANCER
Clouds: AWS
FID: 60000520
FType: AWS Classic Load Balancer is in use for internet-facing applications
GenFinding: yes
Tactic: TA0001 (TA0001)
Tech: T1190 (T1190)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-classic-load-balancer-is-in-use-for-internet-facing-applications

## Description

Internet-facing applications using AWS Classic Load Balancers present a security risk due to their inherent limitations compared to Application Load Balancers (ALBs). Classic Load Balancers lack advanced features like detailed logging, granular security controls, and integration with other AWS security services. Using them for internet-facing applications increases the attack surface, potentially leading to unauthorized access, data breaches, and service disruptions. Attackers could exploit known vulnerabilities in older load balancer versions or leverage misconfigurations to gain entry. The impact of this misconfiguration could be significant, ranging from application downtime to complete compromise of underlying resources. ALBs offer enhanced security features, improved performance, and better scalability, thus mitigating these risks. Migrating to ALBs reduces the attack surface and improves the overall security posture. Remediate this by replacing Classic Load Balancers with ALBs for all internet-facing applications. Implement appropriate security groups and IAM roles to control access to the ALBs. Regularly review and update security configurations, ensuring only necessary ports and protocols are open. Enable detailed logging and monitoring for enhanced threat detection and response.

## Remediation

Manual steps: AWS Classic Load Balancer - Manual remediation steps: To create Application Load Balancer (ALB) refer, https://docs.aws.amazon.com/elasticloadbalancing/latest/application/create-application-load-balancer.html Once Application Load Balancer created, you can delete the reported Classic Load Balancer by, Log in to the AWS console In the console, select the specific region from the region drop-down on the top right corner, for which the alert is generated Navigate to EC2 Dashboard Click on 'Load Balancers', choose the reported load balancer Click on the 'Actions' and from the drop-down click on 'Delete' Click on the 'Yes, Delete'
