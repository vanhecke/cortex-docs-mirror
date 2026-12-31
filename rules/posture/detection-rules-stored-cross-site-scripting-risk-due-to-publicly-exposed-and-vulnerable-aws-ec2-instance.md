# Stored Cross Site Scripting risk due to publicly exposed and vulnerable AWS EC2 instance [Jenkins, CVE-2023-27898]
Sev: High
Type: Detection
Cat: POSTURE
Module: CSPM
Assets: EC2_INSTANCE
Clouds: AWS
FID: 60001081
FType: Stored Cross Site Scripting risk due to publicly exposed and vulnerable AWS EC2 instance [Jenkins, CVE-2023-27898]
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/stored-cross-site-scripting-risk-due-to-publicly-exposed-and-vulnerable-aws-ec2-instance

## Description

Publicly exposed AWS EC2 instances running vulnerable Jenkins applications (CVE-2023-27898) risk stored cross-site scripting (XSS) attacks. Attackers can exploit this vulnerability by injecting malicious scripts into web applications hosted on these instances. Attackers might leverage publicly accessible endpoints to inject malicious scripts into vulnerable Jenkins applications. Successful exploitation could lead to unauthorized access, session hijacking, data exfiltration, and further compromise of the EC2 instance and potentially connected resources. Mitigation involves immediately patching the vulnerable Jenkins application to address CVE-2023-27898. Restricting network access to the EC2 instance using security groups to only allow necessary traffic is crucial. Regular security assessments and vulnerability scanning are also best practices. To prevent future occurrences, implement a robust vulnerability management program, including automated patching and regular security scanning. Ensure proper configuration of security groups and restrict public access to only essential services. Immediately remediate any detected vulnerabilities and harden the EC2 instance.

## Remediation

[INTERNET_EXPOSURE] Restrict access to the AWS EC2 instance by configuring Security group rules Sign in to AWS Console Navigate to EC2 Dashboard Identify the reported EC2 instances that you want to restrict public access Go to the 'Security' tab For each security group listed under the 'Security group' section Select 'Edit inbound rules' Update inbound rules that allow unrestricted access (0.0.0.0/0) such that CIDR range 0.0.0.0/0 do not exists Click 'Save rules' to apply the changes [VULNERABILITY] Identify and access the reported resource affected by CVE-2023-27898 Perform thorough backups of software configurations and data before applying updates Refer below given URL to obtain more details on the vulnerability and fix https://nvd.nist.gov/vuln/detail/CVE-2023-27898
