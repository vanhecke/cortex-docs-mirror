# Remote code execution risk due to publicly exposed and vulnerable AWS EC2 instance [Linux Kernel, CVE-2022-47939]
Sev: High
Type: Detection
Cat: POSTURE
Module: CSPM
Assets: EC2_INSTANCE
Clouds: AWS
FID: 60001076
FType: Remote code execution risk due to publicly exposed and vulnerable AWS EC2 instance [Linux Kernel, CVE-2022-47939]
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/remote-code-execution-risk-due-to-publicly-exposed-and-vulnerable-aws-ec2-instance-linux

## Description

Publicly accessible AWS EC2 instances running vulnerable Linux kernels (CVE-2022-47939) pose a significant remote code execution risk. Attackers can exploit this vulnerability to gain unauthorized access and control. Exploitation involves scanning for publicly exposed EC2 instances and leveraging the CVE-2022-47939 vulnerability to execute arbitrary code. Successful exploitation grants attackers complete system control, enabling data theft, manipulation, or further lateral movement within the organization's infrastructure. This compromises confidentiality, integrity, and availability. Mitigation requires immediate patching of the affected EC2 instances with the necessary kernel updates to address CVE-2022-47939. Restricting public network access to EC2 instances using security groups, only allowing necessary inbound traffic, is crucial. Regular security patching and vulnerability scanning are essential best practices. To prevent future occurrences, enforce strict security group rules, regularly update system software, and implement robust vulnerability management processes. Immediately patch affected systems and review security group configurations.

## Remediation

[INTERNET_EXPOSURE] Restrict access to the AWS EC2 instance by configuring Security group rules Sign in to AWS Console Navigate to EC2 Dashboard Identify the reported EC2 instances that you want to restrict public access Go to the 'Security' tab For each security group listed under the 'Security group' section Select 'Edit inbound rules' Update inbound rules that allow unrestricted access (0.0.0.0/0) such that CIDR range 0.0.0.0/0 do not exists Click 'Save rules' to apply the changes [VULNERABILITY] Identify and access the reported resource affected by CVE-2022-47939 Perform thorough backups of software configurations and data before applying updates Refer below given URL to obtain more details on the vulnerability and fix https://nvd.nist.gov/vuln/detail/CVE-2022-47939
