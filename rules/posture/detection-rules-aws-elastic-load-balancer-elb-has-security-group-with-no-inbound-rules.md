# AWS Elastic Load Balancer (ELB) has security group with no inbound rules
Sev: Low
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AWS_CLASSIC_LOAD_BALANCER
Clouds: AWS
FID: 60000223
FType: AWS Elastic Load Balancer (ELB) has security group with no inbound rules
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1685 (T1685)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-elastic-load-balancer-elb-has-security-group-with-no-inbound-rules

## Description

AWS Elastic Load Balancers (ELBs) lacking inbound security group rules are non-functional and represent a significant security misconfiguration. This prevents legitimate traffic from reaching the ELB, leading to service disruption. An ELB's security group controls network access. Without inbound rules, all incoming traffic is blocked, rendering the ELB inaccessible. This misconfiguration exposes the associated applications to denial-of-service conditions, effectively crippling the service and impacting application availability. Attackers might exploit this to prevent legitimate users from accessing the application. The impact of this misconfiguration is complete service unavailability. Maintaining at least one inbound rule is crucial for ELB functionality and prevents denial-of-service conditions. A properly configured ELB ensures continuous application availability and protects against service disruption. To mitigate this, ensure each ELB security group includes at least one inbound rule allowing traffic on the required ports. Regularly review and update security group rules, adding only necessary inbound rules based on principle of least privilege. Restrict access to only trusted sources and monitor for unauthorized attempts to modify security group configurations.

## Remediation

Manual steps: AWS Classic Load Balancer - Manual remediation steps: Sign into the AWS console In the console, select the specific region from region drop down on the top right corner, for which the alert is generated Navigate to EC2 Dashboard Click on 'Load Balancers', choose the reported load balancer Click on the 'Description' tab, click on the security group, it will open Security Group properties in a new tab in your browser Click on the 'Inbound Rules' If there are no rules, click on 'Edit rules', add an inbound rule according to your ELB functional requirement Click on 'Save'
