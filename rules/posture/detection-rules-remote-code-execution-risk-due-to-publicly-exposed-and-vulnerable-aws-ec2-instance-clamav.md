# Remote code execution risk due to publicly exposed and vulnerable AWS EC2 instance [ClamAV, CVE-2023-20032]
Sev: High
Type: Detection
Cat: POSTURE
Module: CSPM
Assets: EC2_INSTANCE
Clouds: AWS
FID: 60001077
FType: Remote code execution risk due to publicly exposed and vulnerable AWS EC2 instance [ClamAV, CVE-2023-20032]
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/remote-code-execution-risk-due-to-publicly-exposed-and-vulnerable-aws-ec2-instance-clamav

## Description

Publicly accessible AWS EC2 instances with the ClamAV vulnerability (CVE-2023-20032) pose a significant remote code execution risk. Attackers can exploit this vulnerability to gain unauthorized access and control of the instance. Exploitation could involve scanning for publicly exposed instances, identifying the vulnerability, and executing malicious code. This allows attackers 'read' and 'write' access to sensitive data, potentially leading to data breaches, service disruption, or further lateral movement within the organization's infrastructure. Mitigation involves immediately patching the ClamAV vulnerability on the affected EC2 instance using the latest available updates. Restricting network access to the EC2 instance by configuring appropriate security group rules is also critical, limiting access only to necessary internal and external sources. To prevent future occurrences, regularly update all software on EC2 instances, employ automated vulnerability scanning, and implement robust security group configurations. Immediately patch the identified vulnerability and restrict network access to the affected instance.

## Remediation

[INTERNET_EXPOSURE] Restrict access to the AWS EC2 instance by configuring Security group rules Sign in to AWS Console Navigate to EC2 Dashboard Identify the reported EC2 instances that you want to restrict public access Go to the 'Security' tab For each security group listed under the 'Security group' section Select 'Edit inbound rules' Update inbound rules that allow unrestricted access (0.0.0.0/0) such that CIDR range 0.0.0.0/0 do not exists Click 'Save rules' to apply the changes [VULNERABILITY] Identify and access the reported resource affected by CVE-2023-20032 Perform thorough backups of software configurations and data before applying updates Refer below given URL to obtain more details on the vulnerability and fix https://nvd.nist.gov/vuln/detail/CVE-2023-20032
