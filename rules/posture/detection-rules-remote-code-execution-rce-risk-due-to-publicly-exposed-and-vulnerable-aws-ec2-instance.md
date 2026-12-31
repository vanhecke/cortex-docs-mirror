# Remote Code Execution (RCE) risk due to publicly exposed and vulnerable AWS EC2 instance [Node.js, CVE-2021-21315]
Sev: High
Type: Detection
Cat: POSTURE
Module: CSPM
Assets: EC2_INSTANCE
Clouds: AWS
FID: 60001212
FType: Remote Code Execution (RCE) risk due to publicly exposed and vulnerable AWS EC2 instance [Node.js, CVE-2021-21315]
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/remote-code-execution-rce-risk-due-to-publicly-exposed-and-vulnerable-aws-ec2-instance

## Description

Publicly exposed AWS EC2 instances running vulnerable Node.js applications (CVE-2021-21315) risk remote code execution (RCE). Attackers can exploit this vulnerability to gain unauthorized access and control. Attackers might scan for publicly accessible EC2 instances. Discovering a vulnerable Node.js application (CVE-2021-21315), they could inject malicious commands, potentially leading to data breaches, system compromise, or further lateral movement within the environment. This poses a significant risk to data confidentiality, integrity, and availability. Mitigate this risk by immediately patching the vulnerable Node.js application to address CVE-2021-21315. Ensure the EC2 instance is properly configured with appropriate security groups, restricting access only to necessary IP addresses or ranges. Regular vulnerability scanning and penetration testing are crucial preventative measures. To prevent future occurrences, enforce a strict policy for patching applications promptly. Implement robust network segmentation and regularly review security group configurations. Use strong access controls, restricting permissions to authorized users only.

## Remediation

[INTERNET_EXPOSURE] Restrict access to the AWS EC2 instance by configuring Security group rules Sign in to AWS Console Navigate to EC2 Dashboard Identify the reported EC2 instances that you want to restrict public access Go to the 'Security' tab For each security group listed under the 'Security group' section Select 'Edit inbound rules' Update inbound rules that allow unrestricted access (0.0.0.0/0) such that CIDR range 0.0.0.0/0 do not exists Click 'Save rules' to apply the changes [VULNERABILITY] Identify and access the reported resource affected by CVE-2021-21315 Perform thorough backups of software configurations and data before applying updates Refer below given URL to obtain more details on the vulnerability and fix https://nvd.nist.gov/vuln/detail/CVE-2021-21315
