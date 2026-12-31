# Server Side Request Forgery (SSRF) risk due to publicly exposed and vulnerable AWS EC2 instance [Node.js, CVE-2020-28168]
Sev: High
Type: Detection
Cat: POSTURE
Module: CSPM
Assets: EC2_INSTANCE
Clouds: AWS
FID: 60001213
FType: Server Side Request Forgery (SSRF) risk due to publicly exposed and vulnerable AWS EC2 instance [Node.js, CVE-2020-28168]
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/server-side-request-forgery-ssrf-risk-due-to-publicly-exposed-and-vulnerable-aws-ec2-instance

## Description

Publicly exposed AWS EC2 instances running vulnerable Node.js applications (CVE-2020-28168) risk Server-Side Request Forgery (SSRF) attacks. Attackers can exploit this vulnerability to make the server send requests to arbitrary URLs, potentially accessing internal systems or exfiltrating data. The public exposure significantly increases the attack surface. Exploitation involves an attacker sending a crafted request to the vulnerable Node.js application. This triggers the application to make requests to URLs specified by the attacker, including internal systems or services. Successful exploitation leads to data breaches, unauthorized access, and potential lateral movement within the network. Mitigation involves updating the Node.js application to address CVE-2020-28168. This patch removes the vulnerability, preventing attackers from exploiting the SSRF flaw. Additionally, ensure the EC2 instance is not publicly accessible; restrict access using security groups and appropriate network configurations. Employing 'ec2:DescribeInstances' permission with appropriate filtering for your environment will help in restricting access. Immediately update the Node.js application and restrict network access to the EC2 instance. Implement robust input validation and output encoding to prevent future SSRF vulnerabilities. Regularly scan for vulnerabilities and patch promptly.

## Remediation

[INTERNET_EXPOSURE] Restrict access to the AWS EC2 instance by configuring Security group rules Sign in to AWS Console Navigate to EC2 Dashboard Identify the reported EC2 instances that you want to restrict public access Go to the 'Security' tab For each security group listed under the 'Security group' section Select 'Edit inbound rules' Update inbound rules that allow unrestricted access (0.0.0.0/0) such that CIDR range 0.0.0.0/0 do not exists Click 'Save rules' to apply the changes [VULNERABILITY] Identify and access the reported resource affected by CVE-2020-28168 Perform thorough backups of software configurations and data before applying updates Refer below given URL to obtain more details on the vulnerability and fix https://nvd.nist.gov/vuln/detail/CVE-2020-28168
