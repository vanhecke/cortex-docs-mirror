# Remote code execution (RCE) risk due to a publicly exposed AWS EC2 instance with Spring4Shell vulnerability
Sev: Critical
Type: Detection
Cat: POSTURE
Module: CSPM
Assets: EC2_INSTANCE
Clouds: AWS
FID: 60001059
FType: Remote code execution (RCE) risk due to a publicly exposed AWS EC2 instance with Spring4Shell vulnerability
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/remote-code-execution-rce-risk-due-to-a-publicly-exposed-aws-ec2-instance-with-spring4shell

## Description

Publicly accessible AWS EC2 instances with the Spring4Shell vulnerability (CVE-2022-22965 and CVE-2022-22963) pose a significant risk of remote code execution (RCE). Attackers can exploit this vulnerability through the web server, compromising applications on the affected EC2 instance. Successful exploitation allows attackers to execute arbitrary code, leading to data breaches, system control, and service disruption. Public exposure significantly increases the attack surface and ease of compromise. Mitigation involves patching the Spring4Shell vulnerability by updating the Spring framework. Restricting network access to the EC2 instance using security groups, only allowing necessary traffic, is crucial. Regular vulnerability scanning and penetration testing are also essential. Immediately patch the Spring framework to address the vulnerability. Implement security groups to restrict inbound traffic to only trusted sources. Prioritize continuous monitoring and proactive vulnerability management to prevent future exploitation.

## Remediation

[INTERNET_EXPOSURE] Restrict access to the AWS EC2 instance by configuring Security group rules Sign in to AWS Console Navigate to EC2 Dashboard Identify the reported EC2 instances that you want to restrict public access Go to the 'Security' tab For each security group listed under the 'Security group' section Select 'Edit inbound rules' Update inbound rules that allow unrestricted access (0.0.0.0/0) such that CIDR range 0.0.0.0/0 do not exists Click 'Save rules' to apply the changes [VULNERABILITY] Identify and access the reported resource affected by CVE-2022-22963 Perform thorough backups of software configurations and data before applying updates Refer below given URL to obtain more details on the vulnerability and fix https://nvd.nist.gov/vuln/detail/CVE-2022-22963 https://nvd.nist.gov/vuln/detail/CVE-2022-22965
