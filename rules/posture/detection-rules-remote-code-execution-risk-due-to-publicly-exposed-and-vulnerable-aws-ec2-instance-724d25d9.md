# Remote code execution risk due to publicly exposed and vulnerable AWS EC2 instance (Apache Log4j, CVE-2021-44832)
Sev: High
Type: Detection
Cat: POSTURE
Module: CSPM
Assets: EC2_INSTANCE
Clouds: AWS
FID: 60001333
FType: Remote code execution risk due to publicly exposed and vulnerable AWS EC2 instance (Apache Log4j, CVE-2021-44832)
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/remote-code-execution-risk-due-to-publicly-exposed-and-vulnerable-aws-ec2-instance-724d25d9

## Description

Publicly accessible AWS EC2 instances with the Apache Log4j vulnerability (CVE-2021-44832) pose a significant remote code execution risk. An attacker could exploit this vulnerability to gain unauthorized access and control of the affected system. Attackers can scan for publicly exposed EC2 instances and leverage known exploits targeting the Apache Log4j vulnerability. Successful exploitation allows arbitrary code execution, potentially leading to data exfiltration, privilege escalation, and further lateral movement within the cloud environment. This compromises confidentiality, integrity, and availability. Mitigation involves promptly patching the affected EC2 instances with the latest security updates addressing CVE-2021-44832. Restricting network access to only necessary ports and IP addresses using security groups is crucial. Regularly scanning for vulnerabilities and implementing a robust vulnerability management program are also essential best practices. Immediately patch the vulnerable EC2 instance and apply appropriate security group rules to restrict network access. Implement a proactive vulnerability scanning and patching process to prevent similar exposures.

## Remediation

[INTERNET_EXPOSURE] Restrict access to the AWS EC2 instance by configuring Security group rules Sign in to AWS Console Navigate to EC2 Dashboard Identify the reported EC2 instances that you want to restrict public access Go to the 'Security' tab For each security group listed under the 'Security group' section Select 'Edit inbound rules' Update inbound rules that allow unrestricted access (0.0.0.0/0) such that CIDR range 0.0.0.0/0 do not exists Click 'Save rules' to apply the changes [VULNERABILITY] Identify and access the reported resource affected by CVE-2021-44832 Perform thorough backups of software configurations and data before applying updates Refer below given URL to obtain more details on the vulnerability and fix https://nvd.nist.gov/vuln/detail/CVE-2021-44832
