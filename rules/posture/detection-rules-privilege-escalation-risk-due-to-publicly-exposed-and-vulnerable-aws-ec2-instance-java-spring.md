# Privilege escalation risk due to publicly exposed and vulnerable AWS EC2 instance [Java Spring Framework, CVE-2021-22118]
Sev: High
Type: Detection
Cat: POSTURE
Module: CSPM
Assets: EC2_INSTANCE
Clouds: AWS
FID: 60001220
FType: Privilege escalation risk due to publicly exposed and vulnerable AWS EC2 instance [Java Spring Framework, CVE-2021-22118]
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/privilege-escalation-risk-due-to-publicly-exposed-and-vulnerable-aws-ec2-instance-java-spring

## Description

Publicly accessible AWS EC2 instances with the Java Spring Framework vulnerability (CVE-2021-22118) pose a significant privilege escalation risk. Attackers can exploit this vulnerability to gain unauthorized access and control of the affected system. An attacker could scan for publicly exposed EC2 instances and leverage the CVE-2021-22118 vulnerability. Successful exploitation grants elevated privileges, potentially leading to data breaches, system manipulation, or further lateral movement within the environment. This compromises confidentiality, integrity, and availability. Mitigate this risk by immediately patching the vulnerable Java Spring Framework instances to the latest version. Ensure all EC2 instances are properly configured with appropriate security groups to restrict public access, only allowing necessary inbound and outbound traffic. Regular vulnerability scanning and penetration testing are crucial. To prevent future occurrences, implement a robust patch management process. Regularly scan for vulnerabilities and promptly apply patches. Restrict public access to EC2 instances wherever possible, employing least privilege principles for security groups. Implement robust intrusion detection and prevention systems.

## Remediation

[INTERNET_EXPOSURE] Restrict access to the AWS EC2 instance by configuring Security group rules Sign in to AWS Console Navigate to EC2 Dashboard Identify the reported EC2 instances that you want to restrict public access Go to the 'Security' tab For each security group listed under the 'Security group' section Select 'Edit inbound rules' Update inbound rules that allow unrestricted access (0.0.0.0/0) such that CIDR range 0.0.0.0/0 do not exists Click 'Save rules' to apply the changes [VULNERABILITY] Identify and access the reported resource affected by CVE-2021-22118 Perform thorough backups of software configurations and data before applying updates Refer below given URL to obtain more details on the vulnerability and fix https://nvd.nist.gov/vuln/detail/CVE-2021-22118
