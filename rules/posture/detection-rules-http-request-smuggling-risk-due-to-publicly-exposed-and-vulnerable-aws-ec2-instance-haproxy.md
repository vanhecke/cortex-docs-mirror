# HTTP request smuggling risk due to publicly exposed and vulnerable AWS EC2 instance [HAProxy, CVE-2023-25725]
Sev: High
Type: Detection
Cat: POSTURE
Module: CSPM
Assets: EC2_INSTANCE
Clouds: AWS
FID: 60001078
FType: HTTP request smuggling risk due to publicly exposed and vulnerable AWS EC2 instance [HAProxy, CVE-2023-25725]
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/http-request-smuggling-risk-due-to-publicly-exposed-and-vulnerable-aws-ec2-instance-haproxy

## Description

Publicly exposed AWS EC2 instances running vulnerable HAProxy (CVE-2023-25725) pose a significant HTTP request smuggling risk. Attackers can exploit this vulnerability to inject malicious requests, bypassing security controls and potentially gaining unauthorized access. Attackers might leverage this vulnerability by crafting specially formatted HTTP requests. These requests can be used to manipulate the application's state, potentially leading to data breaches, server-side request forgery, or session hijacking. The public exposure of the EC2 instance significantly increases the attack surface and ease of exploitation. Mitigation involves updating HAProxy to a patched version that addresses CVE-2023-25725. This ensures the vulnerability is remediated, preventing attackers from exploiting the flaw. Additionally, ensure the EC2 instance is not publicly accessible unless absolutely necessary, restricting access through appropriate security groups and network configurations. Immediately patch HAProxy to the latest version. Restrict network access to the EC2 instance using security groups, allowing only necessary inbound traffic. Regularly scan for vulnerabilities and maintain up-to-date software.

## Remediation

[INTERNET_EXPOSURE] Restrict access to the AWS EC2 instance by configuring Security group rules Sign in to AWS Console Navigate to EC2 Dashboard Identify the reported EC2 instances that you want to restrict public access Go to the 'Security' tab For each security group listed under the 'Security group' section Select 'Edit inbound rules' Update inbound rules that allow unrestricted access (0.0.0.0/0) such that CIDR range 0.0.0.0/0 do not exists Click 'Save rules' to apply the changes [VULNERABILITY] Identify and access the reported resource affected by CVE-2023-25725 Perform thorough backups of software configurations and data before applying updates Refer below given URL to obtain more details on the vulnerability and fix https://nvd.nist.gov/vuln/detail/CVE-2023-25725
