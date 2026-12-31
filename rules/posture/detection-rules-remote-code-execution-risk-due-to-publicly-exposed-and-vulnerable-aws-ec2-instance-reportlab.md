# Remote code execution risk due to publicly exposed and vulnerable AWS EC2 instance (ReportLab, CVE-2023-33733)
Sev: High
Type: Detection
Cat: POSTURE
Module: CSPM
Assets: EC2_INSTANCE
Clouds: AWS
FID: 60001327
FType: Remote code execution risk due to publicly exposed and vulnerable AWS EC2 instance (ReportLab, CVE-2023-33733)
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/remote-code-execution-risk-due-to-publicly-exposed-and-vulnerable-aws-ec2-instance-reportlab

## Description

Publicly exposed AWS EC2 instances with the ReportLab vulnerability (CVE-2023-33733) pose a significant remote code execution risk. Attackers can exploit this vulnerability to gain unauthorized access and control. Attackers might scan for publicly accessible EC2 instances and identify those running vulnerable ReportLab software. Successful exploitation grants complete system control, enabling data theft, privilege escalation, and further lateral movement within the organization's infrastructure. This compromises confidentiality, integrity, and availability. Mitigation involves patching the ReportLab software to the latest version. Ensure all security groups restrict access to only necessary ports and IP addresses. Regular vulnerability scanning and penetration testing identify and address such exposures proactively. Immediately patch the vulnerable ReportLab application. Restrict public access to the EC2 instance using appropriate security groups and network ACLs. Implement robust security monitoring to detect suspicious activity.

## Remediation

[INTERNET_EXPOSURE] Restrict access to the AWS EC2 instance by configuring Security group rules Sign in to AWS Console Navigate to EC2 Dashboard Identify the reported EC2 instances that you want to restrict public access Go to the 'Security' tab For each security group listed under the 'Security group' section Select 'Edit inbound rules' Update inbound rules that allow unrestricted access (0.0.0.0/0) such that CIDR range 0.0.0.0/0 do not exists Click 'Save rules' to apply the changes [VULNERABILITY] Identify and access the reported resource affected by CVE-2023-33733 Perform thorough backups of software configurations and data before applying updates Refer below given URL to obtain more details on the vulnerability and fix https://nvd.nist.gov/vuln/detail/CVE-2023-33733
