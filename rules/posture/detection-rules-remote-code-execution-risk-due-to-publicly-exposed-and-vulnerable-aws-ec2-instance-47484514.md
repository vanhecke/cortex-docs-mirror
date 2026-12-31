# Remote code execution risk due to publicly exposed and vulnerable AWS EC2 instance (Apache ActiveMQ, CVE-2023-46604)
Sev: High
Type: Detection
Cat: POSTURE
Module: CSPM
Assets: EC2_INSTANCE
Clouds: AWS
FID: 60001324
FType: Remote code execution risk due to publicly exposed and vulnerable AWS EC2 instance (Apache ActiveMQ, CVE-2023-46604)
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/remote-code-execution-risk-due-to-publicly-exposed-and-vulnerable-aws-ec2-instance-47484514

## Description

Publicly exposed AWS EC2 instances running vulnerable Apache ActiveMQ (CVE-2023-46604) pose a significant remote code execution risk. Attackers can exploit this vulnerability to gain unauthorized access and control. Exploitation could occur through network scanning identifying the publicly accessible instance and then leveraging the CVE-2023-46604 vulnerability. Successful compromise allows arbitrary code execution, potentially leading to data breaches, privilege escalation, and further lateral movement within the environment. Mitigate this risk by immediately patching the Apache ActiveMQ application to address CVE-2023-46604. Ensure all security updates are applied promptly and regularly. Restrict network access to the EC2 instance using security groups, limiting inbound connections only to necessary ports and IP addresses. To prevent future occurrences, implement robust vulnerability scanning and patching processes. Regularly review security group configurations and enforce the principle of least privilege for all network access controls.

## Remediation

[INTERNET_EXPOSURE] Restrict access to the AWS EC2 instance by configuring Security group rules Sign in to AWS Console Navigate to EC2 Dashboard Identify the reported EC2 instances that you want to restrict public access Go to the 'Security' tab For each security group listed under the 'Security group' section Select 'Edit inbound rules' Update inbound rules that allow unrestricted access (0.0.0.0/0) such that CIDR range 0.0.0.0/0 do not exists Click 'Save rules' to apply the changes [VULNERABILITY] Identify and access the reported resource affected by CVE-2023-46604 Perform thorough backups of software configurations and data before applying updates Refer below given URL to obtain more details on the vulnerability and fix https://nvd.nist.gov/vuln/detail/CVE-2023-46604
