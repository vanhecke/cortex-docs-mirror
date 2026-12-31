# Secrets exposure risk due to publicly exposed and vulnerable AWS EC2 instance containing secrets
Sev: Critical
Type: Detection
Cat: POSTURE
Module: CSPM
Assets: EC2_INSTANCE
Clouds: AWS
FID: 60001430
FType: Secrets exposure risk due to publicly exposed and vulnerable AWS EC2 instance containing secrets
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/secrets-exposure-risk-due-to-publicly-exposed-and-vulnerable-aws-ec2-instance-containing-secrets

## Description

Publicly exposed and vulnerable AWS EC2 instances with stored secrets pose a significant security risk, enabling unauthorized access and privilege escalation. Attackers can exploit publicly accessible vulnerabilities on these instances to gain initial access. Subsequently, the presence of secrets, such as API keys or database credentials, allows attackers to move laterally within the environment and compromise other systems. This unauthorized access can lead to data breaches, service disruptions, and significant financial losses. Mitigation involves immediately patching known vulnerabilities and restricting public access to EC2 instances. Implementing strong access controls, such as least privilege principles and multi-factor authentication, further reduces the risk of unauthorized access. Regularly rotating secrets and employing robust secret management practices are also crucial. To prevent future occurrences, enforce strong security configurations during instance provisioning, regularly scan for vulnerabilities, and implement a robust security information and event management (SIEM) system to monitor for suspicious activity. 'ec2:DescribeInstances' permission should only be granted to authorized users.

## Remediation

[INTERNET_EXPOSURE] Restrict access to the AWS EC2 instance by configuring Security group rules Sign in to the AWS Console Navigate to the EC2 Dashboard Identify the reported EC2 instances that you want to restrict public access Go to the 'Security' tab For each security group listed under the 'Security group' section Select 'Edit inbound rules' Update inbound rules that allow unrestricted access (0.0.0.0/0) such that the CIDR range 0.0.0.0/0 does not exist. Click 'Save rules' to apply the changes [SECRETS_EXPOSURE] Including sensitive secrets in a host filesystem poses significant security risks. It can lead to privilege escalation, unauthorised access, and application disruptions. Maintain a secure environment by removing secrets from hosts. [VULNERABILITY] Investigate, assess, prioritise, and patch high or critical vulnerabilities Investigate the affected software or package. Understand what the vulnerability is, what it affects, and how it can potentially be exploited. Determine the exploitability of the vulnerability based on your system's configurations and environment. For instance, if the vulnerable software is not currently running or if the package is not in use, it may not be exploitable. Prioritise the vulnerabilities that can be exploited remotely, as they pose a higher risk. Once prioritised, apply patches or updates to fix the vulnerabilities. If patches are not immediately available, consider implementing temporary workarounds or mitigations to reduce the risk until a patch is released.
