# Remote code execution risk due to publicly exposed and vulnerable AWS EC2 instance (Apache Submarine, CVE-2023-46302)
Sev: High
Type: Detection
Cat: POSTURE
Module: CSPM
Assets: EC2_INSTANCE
Clouds: AWS
FID: 60001330
FType: Remote code execution risk due to publicly exposed and vulnerable AWS EC2 instance (Apache Submarine, CVE-2023-46302)
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/remote-code-execution-risk-due-to-publicly-exposed-and-vulnerable-aws-ec2-instance-84ecaba8

## Description

Publicly accessible AWS EC2 instances with the Apache Submarine vulnerability (CVE-2023-46302) pose a significant remote code execution risk. Attackers can exploit this vulnerability to gain unauthorized access and control of the affected system. Compromise occurs when an attacker scans for and identifies publicly exposed EC2 instances running vulnerable Apache Submarine software. Successful exploitation grants the attacker complete control, enabling data exfiltration, privilege escalation, and further lateral movement within the cloud environment. This significantly increases the risk of data breaches and operational disruptions. Mitigation involves immediately patching the vulnerable Apache Submarine instances with the necessary security updates. Restricting network access to only authorized IP addresses and implementing robust intrusion detection systems also reduces the attack surface. Regular security assessments and vulnerability scanning are crucial preventative measures. To prevent future occurrences, enforce least privilege permissions, regularly update software, and utilize security groups to limit network access to essential ports. Proactive vulnerability scanning and patching are vital to maintaining a secure cloud environment.

## Remediation

[INTERNET_EXPOSURE] Restrict access to the AWS EC2 instance by configuring Security group rules Sign in to AWS Console Navigate to EC2 Dashboard Identify the reported EC2 instances that you want to restrict public access Go to the 'Security' tab For each security group listed under the 'Security group' section Select 'Edit inbound rules' Update inbound rules that allow unrestricted access (0.0.0.0/0) such that CIDR range 0.0.0.0/0 do not exists Click 'Save rules' to apply the changes [VULNERABILITY] Identify and access the reported resource affected by CVE-2023-46302 Perform thorough backups of software configurations and data before applying updates Refer below given URL to obtain more details on the vulnerability and fix https://nvd.nist.gov/vuln/detail/CVE-2023-46302
