# Remote code execution risk due to publicly exposed and vulnerable AWS EC2 instance [Apache, CVE-2022-42889]
Sev: Critical
Type: Detection
Cat: POSTURE
Module: CSPM
Assets: EC2_INSTANCE
Clouds: AWS
FID: 60001082
FType: Remote code execution risk due to publicly exposed and vulnerable AWS EC2 instance [Apache, CVE-2022-42889]
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/remote-code-execution-risk-due-to-publicly-exposed-and-vulnerable-aws-ec2-instance-53eebd2c

## Description

Publicly accessible AWS EC2 instances with the Apache vulnerability CVE-2022-42889 allow attackers to execute arbitrary code. Attackers can exploit this vulnerability by sending malicious requests to the exposed instance. Successful exploitation grants complete control, leading to data breaches, service disruptions, or further lateral movement within the environment. This risk is heightened by the public accessibility of the EC2 instance, removing a significant layer of initial protection. Mitigation involves patching the affected Apache instances with the appropriate security updates. This addresses the root cause of the vulnerability, preventing attackers from exploiting the known weakness. Regular security patching and vulnerability scanning are essential best practices for maintaining a secure cloud environment. Immediately patch the vulnerable Apache instances with the latest security updates. Implement robust security monitoring and intrusion detection to identify and respond to potential exploitation attempts. Regularly scan for vulnerabilities and enforce least privilege access controls.

## Remediation

[INTERNET_EXPOSURE] Restrict access to the AWS EC2 instance by configuring Security group rules Sign in to AWS Console Navigate to EC2 Dashboard Identify the reported EC2 instances that you want to restrict public access Go to the 'Security' tab For each security group listed under the 'Security group' section Select 'Edit inbound rules' Update inbound rules that allow unrestricted access (0.0.0.0/0) such that CIDR range 0.0.0.0/0 do not exists Click 'Save rules' to apply the changes [VULNERABILITY] Identify and access the reported resource affected by CVE-2022-42889 Perform thorough backups of software configurations and data before applying updates Refer below given URL to obtain more details on the vulnerability and fix https://nvd.nist.gov/vuln/detail/CVE-2022-42889
