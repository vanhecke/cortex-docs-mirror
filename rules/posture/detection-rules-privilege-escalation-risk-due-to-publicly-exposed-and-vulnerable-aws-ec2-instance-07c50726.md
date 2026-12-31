# Privilege Escalation risk due to publicly exposed and vulnerable AWS EC2 instance [OpenSSL, CVE-2022-3786]
Sev: High
Type: Detection
Cat: POSTURE
Module: CSPM
Assets: EC2_INSTANCE
Clouds: AWS
FID: 60001079
FType: Privilege Escalation risk due to publicly exposed and vulnerable AWS EC2 instance [OpenSSL, CVE-2022-3786]
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/privilege-escalation-risk-due-to-publicly-exposed-and-vulnerable-aws-ec2-instance-07c50726

## Description

Publicly accessible AWS EC2 instances with the OpenSSL vulnerability (CVE-2022-3786) pose a significant privilege escalation risk. An attacker could exploit this vulnerability to gain unauthorized access and control of the affected EC2 instance. Attackers can scan for publicly exposed EC2 instances and leverage automated tools to exploit CVE-2022-3786. Successful exploitation grants elevated privileges, potentially leading to data breaches, system compromise, and further lateral movement within the cloud environment. Mitigation involves immediately patching the vulnerable OpenSSL version on the affected EC2 instance. Restricting public access to EC2 instances through security groups, and implementing robust network segmentation are crucial best practices. Regular vulnerability scanning and patching are essential for preventing similar risks. To prevent future occurrences, regularly scan for vulnerabilities, promptly patch identified issues, and enforce least privilege access. Implement strong network security controls, including security groups and network ACLs, to restrict public access to only necessary resources.

## Remediation

[INTERNET_EXPOSURE] Restrict access to the AWS EC2 instance by configuring Security group rules Sign in to AWS Console Navigate to EC2 Dashboard Identify the reported EC2 instances that you want to restrict public access Go to the 'Security' tab For each security group listed under the 'Security group' section Select 'Edit inbound rules' Update inbound rules that allow unrestricted access (0.0.0.0/0) such that CIDR range 0.0.0.0/0 do not exists Click 'Save rules' to apply the changes [VULNERABILITY] Identify and access the reported resource affected by CVE-2022-3786 Perform thorough backups of software configurations and data before applying updates Refer below given URL to obtain more details on the vulnerability and fix https://nvd.nist.gov/vuln/detail/CVE-2022-3786
