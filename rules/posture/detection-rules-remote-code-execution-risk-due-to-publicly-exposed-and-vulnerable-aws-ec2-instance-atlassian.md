# Remote code execution risk due to publicly exposed and vulnerable AWS EC2 instance (Atlassian Confluence Server/Data Center, CVE-2022-26134)
Sev: Critical
Type: Detection
Cat: POSTURE
Module: CSPM
Assets: EC2_INSTANCE
Clouds: AWS
FID: 60001315
FType: Remote code execution risk due to publicly exposed and vulnerable AWS EC2 instance (Atlassian Confluence Server/Data Center, CVE-2022-26134)
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/remote-code-execution-risk-due-to-publicly-exposed-and-vulnerable-aws-ec2-instance-atlassian

## Description

Publicly exposed AWS EC2 instances running vulnerable Atlassian Confluence Server/Data Center (CVE-2022-26134) pose a significant remote code execution risk. Attackers can exploit this vulnerability by sending a crafted request to the publicly accessible Confluence server. Successful exploitation grants them complete control of the EC2 instance, enabling data breaches, privilege escalation, and further lateral movement within the network. This compromises confidentiality, integrity, and availability of sensitive data and systems. Mitigation involves immediately patching the Confluence server to address CVE-2022-26134. Restricting network access to the EC2 instance using security groups, only allowing necessary inbound traffic, is crucial. Regular vulnerability scanning and penetration testing should be implemented. To prevent future occurrences, enforce a robust patch management process for all applications. Regularly review and update security group configurations. Employ least privilege access controls and monitor network traffic for suspicious activity. Implement intrusion detection and prevention systems.

## Remediation

[INTERNET_EXPOSURE] Restrict access to the AWS EC2 instance by configuring Security group rules Sign in to AWS Console Navigate to EC2 Dashboard Identify the reported EC2 instances that you want to restrict public access Go to the 'Security' tab For each security group listed under the 'Security group' section Select 'Edit inbound rules' Update inbound rules that allow unrestricted access (0.0.0.0/0) such that CIDR range 0.0.0.0/0 do not exists Click 'Save rules' to apply the changes [VULNERABILITY] Identify and access the reported resource affected by CVE-2022-26134 Perform thorough backups of software configurations and data before applying updates Refer below given URL to obtain more details on the vulnerability and fix https://nvd.nist.gov/vuln/detail/CVE-2022-26134
