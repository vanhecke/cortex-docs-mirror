# Remote code execution risk due to publicly exposed and vulnerable AWS EC2 instance (Apache APISIX, CVE-2022-24112)
Sev: Critical
Type: Detection
Cat: POSTURE
Module: CSPM
Assets: EC2_INSTANCE
Clouds: AWS
FID: 60001312
FType: Remote code execution risk due to publicly exposed and vulnerable AWS EC2 instance (Apache APISIX, CVE-2022-24112)
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/remote-code-execution-risk-due-to-publicly-exposed-and-vulnerable-aws-ec2-instance-92658223

## Description

Publicly exposed AWS EC2 instances running vulnerable Apache APISIX (CVE-2022-24112) pose a significant remote code execution risk. Attackers can exploit this vulnerability to gain unauthorized access and control of the affected system. Exploitation could occur through network scanning identifying publicly accessible instances with the vulnerable Apache APISIX version. Successful exploitation grants attackers 'SYSTEM' level privileges, facilitating data breaches, lateral movement, and further compromise of other resources within the cloud environment. This significantly increases the risk of data loss, financial damage, and reputational harm. Mitigation involves patching the vulnerable Apache APISIX instances to the latest version. This eliminates the remote code execution vulnerability, significantly reducing the attack surface. Regular security scanning and vulnerability management are essential to identify and remediate such weaknesses proactively. Immediately patch the vulnerable Apache APISIX instances. Implement robust security group rules restricting public access to only necessary ports and protocols. Regularly scan for vulnerabilities and ensure systems are updated promptly.

## Remediation

[INTERNET_EXPOSURE] Restrict access to the AWS EC2 instance by configuring Security group rules Sign in to AWS Console Navigate to EC2 Dashboard Identify the reported EC2 instances that you want to restrict public access Go to the 'Security' tab For each security group listed under the 'Security group' section Select 'Edit inbound rules' Update inbound rules that allow unrestricted access (0.0.0.0/0) such that CIDR range 0.0.0.0/0 do not exists Click 'Save rules' to apply the changes [VULNERABILITY] Identify and access the reported resource affected by CVE-2022-24112 Perform thorough backups of software configurations and data before applying updates Refer below given URL to obtain more details on the vulnerability and fix https://nvd.nist.gov/vuln/detail/CVE-2022-24112
