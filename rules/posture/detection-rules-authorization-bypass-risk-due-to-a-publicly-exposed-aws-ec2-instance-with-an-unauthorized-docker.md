# Authorization bypass risk due to a publicly exposed AWS EC2 instance with an unauthorized Docker API access vulnerability (Docker, CVE-2024-41110)
Sev: Critical
Type: Detection
Cat: POSTURE
Module: CSPM
Assets: EC2_INSTANCE
Clouds: AWS
FID: 60001446
FType: Authorization bypass risk due to a publicly exposed AWS EC2 instance with an unauthorized Docker API access vulnerability (Docker, CVE-2024-41110)
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/authorization-bypass-risk-due-to-a-publicly-exposed-aws-ec2-instance-with-an-unauthorized-docker

## Description

Publicly accessible AWS EC2 instances with Docker Engine versions 19.03.x and later, including Docker Desktop versions up to v4.32.0, are vulnerable to CVE-2024-41110, allowing authorization bypass. Attackers could exploit this attack path by sending malicious API requests to the publicly exposed Docker daemon. This bypasses authorization, enabling arbitrary command execution and privilege escalation within the compromised EC2 instance, potentially leading to data breaches or further lateral movement within the AWS environment. Mitigate this risk by immediately patching the vulnerable Docker Engine to a version that addresses CVE-2024-41110. Ensure the EC2 instance is not publicly accessible; use security groups to restrict inbound traffic to only necessary ports and IPs. Regularly update Docker and host OS. Restrict public network access to the EC2 instance. Apply the Docker patch immediately. Implement robust network segmentation and regularly scan for vulnerabilities.

## Remediation

[INTERNET_EXPOSURE] Restrict access to the AWS EC2 instance by configuring Security group rules Sign in to AWS Console Navigate to the EC2 Dashboard Identify the reported EC2 instances that you want to restrict public access Go to the 'Security' tab For each security group listed under the 'Security group' section Select 'Edit inbound rules' Update inbound rules that allow unrestricted access (0.0.0.0/0) such that CIDR range 0.0.0.0/0 does not exist. Click 'Save rules' to apply the changes [VULNERABILITY] Identify and access the reported resource affected by CVE-2024-41110 Perform thorough backups of software configurations and data before applying updates Refer to the given URL to obtain more details on the vulnerability and fix https://nvd.nist.gov/vuln/detail/CVE-2024-41110
