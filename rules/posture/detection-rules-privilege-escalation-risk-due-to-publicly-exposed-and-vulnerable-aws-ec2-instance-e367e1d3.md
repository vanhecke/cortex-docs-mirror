# Privilege escalation risk due to publicly exposed and vulnerable AWS EC2 instance [OpenSSL, CVE-2022-3602]
Sev: High
Type: Detection
Cat: POSTURE
Module: CSPM
Assets: EC2_INSTANCE
Clouds: AWS
FID: 60001084
FType: Privilege escalation risk due to publicly exposed and vulnerable AWS EC2 instance [OpenSSL, CVE-2022-3602]
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/privilege-escalation-risk-due-to-publicly-exposed-and-vulnerable-aws-ec2-instance-e367e1d3

## Description

Publicly accessible AWS EC2 instances with the OpenSSL vulnerability (CVE-2022-3602) pose a significant privilege escalation risk. Attackers can exploit this vulnerability to gain unauthorized access and control of the affected EC2 instance. An attacker could leverage the publicly exposed nature of the EC2 instance to scan for and exploit the CVE-2022-3602 vulnerability in OpenSSL. Successful exploitation allows the attacker to elevate their privileges, potentially gaining root access and compromising sensitive data or resources. Mitigation involves immediately patching the vulnerable OpenSSL version on the affected EC2 instance. Restricting network access to the EC2 instance, using security groups to allow only necessary inbound traffic, is crucial. Regular vulnerability scanning and patching are essential best practices. To prevent future occurrences, implement robust security group configurations to restrict public access unless absolutely required. Regularly update and patch the operating systems and applications on all EC2 instances. Employ automated vulnerability scanning and patching processes to maintain a secure environment.

## Remediation

[INTERNET_EXPOSURE] Restrict access to the AWS EC2 instance by configuring Security group rules Sign in to AWS Console Navigate to EC2 Dashboard Identify the reported EC2 instances that you want to restrict public access Go to the 'Security' tab For each security group listed under the 'Security group' section Select 'Edit inbound rules' Update inbound rules that allow unrestricted access (0.0.0.0/0) such that CIDR range 0.0.0.0/0 do not exists Click 'Save rules' to apply the changes [VULNERABILITY] Identify and access the reported resource affected by CVE-2022-3602 Perform thorough backups of software configurations and data before applying updates Refer below given URL to obtain more details on the vulnerability and fix https://nvd.nist.gov/vuln/detail/CVE-2022-3602
