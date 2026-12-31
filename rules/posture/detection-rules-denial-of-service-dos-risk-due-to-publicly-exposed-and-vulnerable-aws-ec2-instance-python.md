# Denial of Service (DoS) risk due to publicly exposed and vulnerable AWS EC2 instance [Python, CVE-2021-20270]
Sev: High
Type: Detection
Cat: POSTURE
Module: CSPM
Assets: EC2_INSTANCE
Clouds: AWS
FID: 60001215
FType: Denial of Service (DoS) risk due to publicly exposed and vulnerable AWS EC2 instance [Python, CVE-2021-20270]
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/denial-of-service-dos-risk-due-to-publicly-exposed-and-vulnerable-aws-ec2-instance-python

## Description

Publicly exposed AWS EC2 instances running vulnerable Python applications (CVE-2021-20270) pose a significant Denial of Service (DoS) risk. Attackers can exploit this vulnerability to exhaust system resources, rendering the instance unresponsive and impacting service availability. Attackers might scan for publicly accessible EC2 instances and identify those running vulnerable Python versions. Successful exploitation of CVE-2021-20270 can lead to a DoS condition, disrupting services and potentially affecting other dependent systems. This compromises the availability of applications and data hosted on the affected instance. Mitigate this risk by immediately patching the vulnerable Python application to address CVE-2021-20270. Ensure all security updates are applied promptly. Restrict network access to the EC2 instance, limiting exposure only to necessary internal and external IP addresses using security groups. This reduces the attack surface. To prevent future occurrences, implement robust vulnerability scanning and patching processes. Regularly review security group configurations and ensure only authorized access is permitted. Immediately investigate and remediate any identified vulnerabilities.

## Remediation

[INTERNET_EXPOSURE] Restrict access to the AWS EC2 instance by configuring Security group rules Sign in to AWS Console Navigate to EC2 Dashboard Identify the reported EC2 instances that you want to restrict public access Go to the 'Security' tab For each security group listed under the 'Security group' section Select 'Edit inbound rules' Update inbound rules that allow unrestricted access (0.0.0.0/0) such that CIDR range 0.0.0.0/0 do not exists Click 'Save rules' to apply the changes [VULNERABILITY] Identify and access the reported resource affected by CVE-2021-20270 Perform thorough backups of software configurations and data before applying updates Refer below given URL to obtain more details on the vulnerability and fix https://nvd.nist.gov/vuln/detail/CVE-2021-20270
