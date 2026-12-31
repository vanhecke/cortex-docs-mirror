# Remote code execution risk due to publicly exposed and vulnerable AWS EC2 instance (OpenSSH, CVE-2023-38408)
Sev: High
Type: Detection
Cat: POSTURE
Module: CSPM
Assets: EC2_INSTANCE
Clouds: AWS
FID: 60001321
FType: Remote code execution risk due to publicly exposed and vulnerable AWS EC2 instance (OpenSSH, CVE-2023-38408)
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/remote-code-execution-risk-due-to-publicly-exposed-and-vulnerable-aws-ec2-instance-openssh

## Description

Publicly exposed AWS EC2 instances with the vulnerable OpenSSH (CVE-2023-38408) present a significant remote code execution risk. Attackers can exploit this vulnerability to gain unauthorized access and control of the affected system. Attackers may scan for publicly accessible EC2 instances and identify those running vulnerable OpenSSH versions. Successful exploitation allows arbitrary code execution, leading to data breaches, privilege escalation, and lateral movement within the cloud environment. This compromises data confidentiality, integrity, and availability. Mitigation involves immediately patching the vulnerable OpenSSH instances to the latest version. Restricting public access to EC2 instances through security groups, only allowing necessary inbound traffic, is crucial. Regular vulnerability scanning and patching are essential security best practices. To prevent exploitation, update OpenSSH to a patched version. Implement robust security group rules limiting inbound connections to only necessary ports and IP addresses. Regularly scan for vulnerabilities and enforce a strict patching schedule to prevent future exposures.

## Remediation

[INTERNET_EXPOSURE] Restrict access to the AWS EC2 instance by configuring Security group rules Sign in to AWS Console Navigate to EC2 Dashboard Identify the reported EC2 instances that you want to restrict public access Go to the 'Security' tab For each security group listed under the 'Security group' section Select 'Edit inbound rules' Update inbound rules that allow unrestricted access (0.0.0.0/0) such that CIDR range 0.0.0.0/0 do not exists Click 'Save rules' to apply the changes [VULNERABILITY] Identify and access the reported resource affected by CVE-2023-38408 Perform thorough backups of software configurations and data before applying updates Refer below given URL to obtain more details on the vulnerability and fix https://nvd.nist.gov/vuln/detail/CVE-2023-38408
