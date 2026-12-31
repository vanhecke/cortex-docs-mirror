# Privilege escalation and lateral movement risk due to a publicly exposed and vulnerable AWS EC2 instance not configured with Metadata Service v2 (IMDSv2)
Sev: High
Type: Detection
Cat: POSTURE
Module: CSPM
Assets: EC2_INSTANCE
Clouds: AWS
FID: 60001062
FType: Privilege escalation and lateral movement risk due to a publicly exposed and vulnerable AWS EC2 instance not configured with Metadata Service v2 (IMDSv2)
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/privilege-escalation-and-lateral-movement-risk-due-to-a-publicly-ec2-instance-ce6240f6

## Description

A publicly exposed, vulnerable AWS EC2 instance lacking IMDSv2 configuration presents a significant security risk, enabling attackers to gain unauthorized access and potentially escalate privileges. Attackers could exploit this attack path by leveraging publicly accessible vulnerabilities on the EC2 instance to gain initial access. Compromising an instance with IMDSv1 allows attackers to retrieve sensitive metadata, including temporary credentials, facilitating lateral movement and data exfiltration. This increases the risk of data breaches and unauthorized access to other AWS resources. Mitigate this risk by immediately configuring IMDSv2 for all EC2 instances. IMDSv2 requires explicit requests for metadata, enhancing security by reducing the attack surface and minimizing the risk of credential theft. Restricting public access to EC2 instances through security groups and network ACLs is also crucial. To prevent exploitation, enforce IMDSv2 and immediately remediate all reported vulnerabilities. Implement robust security groups and network ACLs to prevent public access to EC2 instances. Regularly scan for vulnerabilities and promptly address identified issues.

## Remediation

[INTERNET_EXPOSURE] Restrict access to the AWS EC2 instance by configuring Security group rules Sign in to AWS Console Navigate to EC2 Dashboard Identify the reported EC2 instances that you want to restrict public access Go to the 'Security' tab For each security group listed under the 'Security group' section Select 'Edit inbound rules' Update inbound rules that allow unrestricted access (0.0.0.0/0) such that CIDR range 0.0.0.0/0 do not exists Click 'Save rules' to apply the changes [MISCONFIGURATION] Log in to the AWS Console In the console, select the specific region from the region drop-down on the top right corner, for which the alert is generated. Refer 'Configure instance metadata options for existing instances' section from follwoing URL https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/configuring-instance-metadata-service.html NOTE: Make a precaution before you enforce the use of IMDSv2, as applications or agents that use IMDSv1 for instance metadata access will break. [VULNERABILITY] Investigate, assess, prioritize, and patch high or critical vulnerabilities 1: Investigate the affected software or package. Understand what the vulnerability is, what it affects, and how it can potentially be exploited. 2: Determine the exploitability of the vulnerability based on your system's configurations and environment. For instance, if the vulnerable software is not currently running or if the package is not in use, it may not be exploitable. 3: Prioritize the vulnerabilities that can be exploited remotely as they pose a higher risk. Once prioritized, apply patches or updates to fix the vulnerabilities. If patches are not immediately available, consider implementing temporary workarounds or mitigations to reduce the risk until a patch is released.
