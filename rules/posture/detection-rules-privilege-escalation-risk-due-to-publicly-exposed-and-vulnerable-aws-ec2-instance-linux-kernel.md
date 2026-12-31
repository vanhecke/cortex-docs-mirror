# Privilege escalation risk due to publicly exposed and vulnerable AWS EC2 instance [Linux Kernel, CVE-2022-0847]
Sev: High
Type: Detection
Cat: POSTURE
Module: CSPM
Assets: EC2_INSTANCE
Clouds: AWS
FID: 60001083
FType: Privilege escalation risk due to publicly exposed and vulnerable AWS EC2 instance [Linux Kernel, CVE-2022-0847]
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/privilege-escalation-risk-due-to-publicly-exposed-and-vulnerable-aws-ec2-instance-linux-kernel

## Description

Publicly accessible AWS EC2 instances with the Linux kernel vulnerability CVE-2022-0847 pose a significant privilege escalation risk. Attackers can exploit this vulnerability to gain unauthorized access and control of the affected EC2 instance. Successful exploitation could lead to data breaches, system compromise, and further lateral movement within the environment. Exploitation involves attackers scanning for publicly exposed EC2 instances and then leveraging the CVE-2022-0847 vulnerability to gain root privileges. This allows them to execute arbitrary code, potentially leading to complete control of the system and access to sensitive data. The public exposure significantly increases the attack surface and ease of exploitation. Mitigation requires patching the affected EC2 instances with the appropriate security updates to address CVE-2022-0847. Restricting network access to only authorized IP addresses or VPCs reduces the attack surface. Regularly scanning for vulnerabilities and implementing strong security controls are crucial best practices. To prevent exploitation, immediately patch the vulnerable instances with the latest kernel updates. Enforce least privilege, restrict network access using security groups, and implement robust vulnerability scanning and patching processes. Regularly review 'ec2:DescribeInstances' permissions assigned to users and roles.

## Remediation

[INTERNET_EXPOSURE] Restrict access to the AWS EC2 instance by configuring Security group rules Sign in to AWS Console Navigate to EC2 Dashboard Identify the reported EC2 instances that you want to restrict public access Go to the 'Security' tab For each security group listed under the 'Security group' section Select 'Edit inbound rules' Update inbound rules that allow unrestricted access (0.0.0.0/0) such that CIDR range 0.0.0.0/0 do not exists Click 'Save rules' to apply the changes [VULNERABILITY] Identify and access the reported resource affected by CVE-2022-0847 Perform thorough backups of software configurations and data before applying updates Refer below given URL to obtain more details on the vulnerability and fix https://nvd.nist.gov/vuln/detail/CVE-2022-0847
