# Command injection risk due to publicly exposed and vulnerable AWS EC2 instance (Atlassian Bitbucket Server and Data Center, CVE-2022-36804)
Sev: Critical
Type: Detection
Cat: POSTURE
Module: CSPM
Assets: EC2_INSTANCE
Clouds: AWS
FID: 60001318
FType: Command injection risk due to publicly exposed and vulnerable AWS EC2 instance (Atlassian Bitbucket Server and Data Center, CVE-2022-36804)
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/command-injection-risk-due-to-publicly-exposed-and-vulnerable-aws-ec2-instance-atlassian

## Description

Publicly exposed AWS EC2 instances running vulnerable Atlassian Bitbucket Server and Data Center (CVE-2022-36804) pose a significant command injection risk. Attackers could exploit this attack path by leveraging the publicly accessible nature of the EC2 instance and the known command injection vulnerability (CVE-2022-36804) in Atlassian Bitbucket Server and Data Center. This allows them to execute arbitrary commands on the host OS, potentially leading to complete system compromise, data breaches, and privilege escalation to other systems. Risks include data loss, financial losses, and reputational damage. Mitigation involves immediately patching the Atlassian Bitbucket Server and Data Center application to address CVE-2022-36804. Restricting network access to the EC2 instance by configuring appropriate security groups, removing unnecessary inbound rules, and implementing robust network segmentation is crucial to prevent unauthorized access. To prevent future occurrences, implement a robust vulnerability management program with automated patching. Regularly scan for vulnerabilities, enforce least privilege access, and strictly control inbound and outbound network traffic to AWS EC2 instances. Immediately patch the vulnerable application and restrict public access.

## Remediation

[INTERNET_EXPOSURE] Restrict access to the AWS EC2 instance by configuring Security group rules Sign in to AWS Console Navigate to EC2 Dashboard Identify the reported EC2 instances that you want to restrict public access Go to the 'Security' tab For each security group listed under the 'Security group' section Select 'Edit inbound rules' Update inbound rules that allow unrestricted access (0.0.0.0/0) such that CIDR range 0.0.0.0/0 do not exists Click 'Save rules' to apply the changes [VULNERABILITY] Identify and access the reported resource affected by CVE-2022-36804 Perform thorough backups of software configurations and data before applying updates Refer below given URL to obtain more details on the vulnerability and fix https://nvd.nist.gov/vuln/detail/CVE-2022-36804
