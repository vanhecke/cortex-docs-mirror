# Privilege Escalation risk due to publicly exposed and vulnerable AWS EC2 instance [Polkit, CVE-2021-4034]
Sev: High
Type: Detection
Cat: POSTURE
Module: CSPM
Assets: EC2_INSTANCE
Clouds: AWS
FID: 60001080
FType: Privilege Escalation risk due to publicly exposed and vulnerable AWS EC2 instance [Polkit, CVE-2021-4034]
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/privilege-escalation-risk-due-to-publicly-exposed-and-vulnerable-aws-ec2-instance-polkit

## Description

Publicly exposed AWS EC2 instances vulnerable to Polkit CVE-2021-4034 pose a significant privilege escalation risk. Attackers can exploit this vulnerability to gain unauthorized access and control of the affected system. Attackers may scan for publicly accessible EC2 instances and identify those running vulnerable versions of Polkit. Successful exploitation grants elevated privileges, potentially leading to data breaches, system compromise, and further lateral movement within the cloud environment. This risk is heightened by the public exposure, eliminating the need for initial network penetration. Mitigation involves patching the vulnerable Polkit version on all affected EC2 instances. Regular security patching and vulnerability scanning are crucial best practices. Implementing robust network segmentation and access control lists can also limit the impact of a successful compromise. Immediately patch the affected EC2 instances with the latest Polkit update. Regularly scan for vulnerabilities and maintain an updated inventory of EC2 instances, enforcing strong access controls and network segmentation to minimize the attack surface.

## Remediation

[INTERNET_EXPOSURE] Restrict access to the AWS EC2 instance by configuring Security group rules Sign in to AWS Console Navigate to EC2 Dashboard Identify the reported EC2 instances that you want to restrict public access Go to the 'Security' tab For each security group listed under the 'Security group' section Select 'Edit inbound rules' Update inbound rules that allow unrestricted access (0.0.0.0/0) such that CIDR range 0.0.0.0/0 do not exists Click 'Save rules' to apply the changes [VULNERABILITY] Identify and access the reported resource affected by CVE-2021-4034 Perform thorough backups of software configurations and data before applying updates Refer below given URL to obtain more details on the vulnerability and fix https://nvd.nist.gov/vuln/detail/CVE-2021-4034
