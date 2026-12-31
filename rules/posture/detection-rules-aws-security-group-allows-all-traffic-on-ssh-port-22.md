# AWS Security Group allows all traffic on SSH port (22)
Sev: Low
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: EC2_SECURITY_GROUP
Clouds: AWS
FID: 60000023
FType: AWS Security Group allows all traffic on SSH port (22)
GenFinding: yes
Tactic: TA0001 (TA0001)
Tech: T1133 (T1133)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-security-group-allows-all-traffic-on-ssh-port-22

## Description

AWS Security Groups permitting unrestricted inbound SSH (port 22) traffic present a significant security risk. An attacker could easily exploit this misconfiguration to gain unauthorized access to the instances associated with these security groups. The AWS Security Group acts as a virtual firewall for your Virtual Machine instances. By allowing all traffic on port 22, you bypass crucial security controls, leaving your systems vulnerable to brute-force attacks, unauthorized logins, and potential lateral movement within your network. This opens a direct pathway for malicious actors. Successful exploitation could lead to data breaches, system compromise, and disruption of services. Restricting SSH access to only trusted IP addresses is critical to minimizing this risk. This significantly reduces the attack surface and protects your environment from unauthorized access attempts. To mitigate this risk, immediately review all Security Groups allowing unrestricted SSH access. Configure your Security Groups to allow inbound SSH connections only from explicitly defined, trusted IP addresses or ranges. Regularly audit these rules and promptly remove any unnecessary or outdated entries.

## Remediation

Manual steps: EC2 Security Group - Manual remediation steps: Before making any changes, please check the impact to your applications/services. If the Security Group reported indeed need to restrict all traffic, follow the instructions below: Log in to the AWS Console Navigate to the 'VPC' service Select the 'Security Group' reported in the alert Click on the 'Inbound Rule' Remove the rule which has 'Source' value as 0.0.0.0/0 or ::/0 and 'Port Range' value as 22 (or range containing 22)
