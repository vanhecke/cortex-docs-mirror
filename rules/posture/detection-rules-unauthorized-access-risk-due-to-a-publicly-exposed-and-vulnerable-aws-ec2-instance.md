# Unauthorized access risk due to a publicly exposed and vulnerable AWS EC2 instance
Sev: High
Type: Detection
Cat: POSTURE
Module: CSPM
Assets: EC2_INSTANCE
Clouds: AWS
FID: 60001009
FType: Unauthorized access risk due to a publicly exposed and vulnerable AWS EC2 instance
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/unauthorized-access-risk-due-to-a-publicly-exposed-and-vulnerable-aws-ec2-instance

## Description

Publicly accessible AWS EC2 instances with critical or high vulnerabilities pose a significant security risk. These vulnerabilities can be exploited by malicious actors to gain unauthorized access and compromise sensitive data. Attackers could leverage known exploits to gain shell access, escalate privileges, and exfiltrate data. The public exposure eliminates the need for initial reconnaissance, making the instances easy targets for automated scanning and exploitation tools. Compromise could lead to data breaches, service disruptions, and reputational damage. Mitigate this risk by immediately patching identified vulnerabilities. Ensure all security updates are applied promptly, prioritizing those addressing critical and high severity issues. Regular vulnerability scanning is also crucial for proactive identification. Restrict public access to EC2 instances whenever possible. Utilize security groups and network ACLs to control inbound and outbound traffic. Implement least privilege access controls, allowing only necessary traffic. Regular security audits and penetration testing can further enhance the security posture.

## Remediation

[INTERNET_EXPOSURE] Restrict access to the AWS EC2 instance by configuring Security group rules Sign in to AWS Console Navigate to EC2 Dashboard Identify the reported EC2 instances that you want to restrict public access Go to the 'Security' tab For each security group listed under the 'Security group' section Select 'Edit inbound rules' Update inbound rules that allow unrestricted access (0.0.0.0/0) such that CIDR range 0.0.0.0/0 do not exists Click 'Save rules' to apply the changes [VULNERABILITY] Investigate, assess, prioritize, and patch high or critical vulnerabilities 1: Investigate the affected software or package. Understand what the vulnerability is, what it affects, and how it can potentially be exploited. 2: Determine the exploitability of the vulnerability based on your system's configurations and environment. For instance, if the vulnerable software is not currently running or if the package is not in use, it may not be exploitable. 3: Prioritize the vulnerabilities that can be exploited remotely as they pose a higher risk. Once prioritized, apply patches or updates to fix the vulnerabilities. If patches are not immediately available, consider implementing temporary workarounds or mitigations to reduce the risk until a patch is released.
