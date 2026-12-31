# Denial of Service (DoS) risk due to publicly exposed and vulnerable AWS EC2 instance [Java Spring Framework, CVE-2021-22119]
Sev: High
Type: Detection
Cat: POSTURE
Module: CSPM
Assets: EC2_INSTANCE
Clouds: AWS
FID: 60001234
FType: Denial of Service (DoS) risk due to publicly exposed and vulnerable AWS EC2 instance [Java Spring Framework, CVE-2021-22119]
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/denial-of-service-dos-risk-due-to-publicly-exposed-and-vulnerable-aws-ec2-instance-java

## Description

Publicly exposed AWS EC2 instances with the vulnerable Java Spring Framework (CVE-2021-22119) pose a significant Denial of Service (DoS) risk. Attackers can exploit this vulnerability to exhaust system resources, rendering the EC2 instance and potentially dependent services unavailable. This impacts service availability and business operations. Attackers may scan for publicly accessible EC2 instances and leverage automated tools to identify and exploit the CVE-2021-22119 vulnerability. Successful exploitation leads to a DoS condition, disrupting application functionality and potentially causing significant business disruption. The public exposure significantly increases the likelihood of successful attack. Mitigate this risk by immediately patching the vulnerable Java Spring Framework instances. Apply the necessary security updates to address CVE-2021-22119. Ensure all security groups are correctly configured to restrict inbound and outbound network traffic to only necessary ports and IPs, removing unnecessary public access. This minimizes the attack surface and prevents unauthorized access. Restrict public access to EC2 instances. Implement robust network segmentation and regularly scan for vulnerabilities using automated tools. Prioritize patching of critical vulnerabilities and enforce strong access control policies to prevent future exposure.

## Remediation

[INTERNET_EXPOSURE] Restrict access to the AWS EC2 instance by configuring Security group rules Sign in to AWS Console Navigate to EC2 Dashboard Identify the reported EC2 instances that you want to restrict public access Go to the 'Security' tab For each security group listed under the 'Security group' section Select 'Edit inbound rules' Update inbound rules that allow unrestricted access (0.0.0.0/0) such that CIDR range 0.0.0.0/0 do not exists Click 'Save rules' to apply the changes [VULNERABILITY] Identify and access the reported resource affected by CVE-2021-22119 Perform thorough backups of software configurations and data before applying updates Refer below given URL to obtain more details on the vulnerability and fix https://nvd.nist.gov/vuln/detail/CVE-2021-22119
