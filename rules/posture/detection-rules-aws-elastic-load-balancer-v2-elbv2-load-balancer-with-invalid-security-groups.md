# AWS Elastic Load Balancer v2 (ELBv2) load balancer with invalid security groups
Sev: Informational
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AWS_LOAD_BALANCER
Clouds: AWS
FID: 60000518
FType: AWS Elastic Load Balancer v2 (ELBv2) load balancer with invalid security groups
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-elastic-load-balancer-v2-elbv2-load-balancer-with-invalid-security-groups

## Description

AWS Elastic Load Balancers (ELBv2) lacking properly configured security groups represent a significant security risk. These load balancers, without appropriate inbound and outbound rules, will effectively block all traffic, rendering them unusable and potentially disrupting critical applications or services. Elastic Load Balancers manage incoming and outgoing traffic for multiple instances. Incorrectly configured security groups prevent the load balancer from functioning correctly. An attacker could exploit this misconfiguration by leveraging the lack of network controls. This would lead to a denial of service for legitimate users or potential unauthorized access if the misconfiguration is coupled with other vulnerabilities. The impact of this misconfiguration is the complete unavailability of the services behind the affected ELBv2. This disruption causes service outages and impacts business operations. Implementing proper security group rules ensures that only authorized traffic reaches the load balancer and the instances behind it, preventing unauthorized access and improving overall security posture. To mitigate this, ensure each ELBv2 has at least one inbound and one outbound security group rule allowing necessary traffic. Regularly review and update security group rules to reflect current application needs and security best practices. Restrict access to only necessary ports and IP addresses, utilizing principle of least privilege.

## Remediation

Sign into the AWS console In the console, select the specific region from region drop down on the top right corner, for which the alert is generated Navigate to EC2 dashboard In the navigation pane, under 'LOAD BALANCING', click on 'Load Balancers' Select reported Elastic Load Balancer Click on the 'Security' tab, click on each security group, it will open Security Group properties in a new tab in your browser. For to check the Inbound rule, Click on the 'Inbound Rules' If there are no rules, click on 'Edit rules', add an inbound rule according to your ELBv2 functional requirement. For to check the Outbound rule, Click on the 'Outbound Rules' If there are no rules, click on 'Edit rules', add an outbound rule according to your ELBv2 functional requirement. Click on 'Save'
