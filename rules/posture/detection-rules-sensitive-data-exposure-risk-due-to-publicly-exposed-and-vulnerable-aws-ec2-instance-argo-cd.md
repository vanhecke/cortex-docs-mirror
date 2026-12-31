# Sensitive data exposure risk due to publicly exposed and vulnerable AWS EC2 instance (Argo CD, CVE-2022-24348)
Sev: High
Type: Detection
Cat: POSTURE
Module: CSPM
Assets: EC2_INSTANCE
Clouds: AWS
FID: 60001309
FType: Sensitive data exposure risk due to publicly exposed and vulnerable AWS EC2 instance (Argo CD, CVE-2022-24348)
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/sensitive-data-exposure-risk-due-to-publicly-exposed-and-vulnerable-aws-ec2-instance-argo-cd

## Description

Publicly exposed AWS EC2 instances with the Argo CD vulnerability (CVE-2022-24348) risk sensitive data exposure. Unauthorized access could compromise confidential information like secrets and API keys. Attackers can exploit the CVE-2022-24348 vulnerability on a publicly accessible EC2 instance. Successful exploitation grants complete host control, enabling lateral movement within the organization's infrastructure and potentially leading to data breaches and reputational damage. Mitigate this risk by ensuring EC2 instances are not publicly accessible. Restrict access using security groups, limiting inbound traffic to only necessary ports and IP addresses. Patch the Argo CD vulnerability promptly by updating to the latest version. Immediately revoke any unnecessary ‘ec2:RunInstances’ permissions. Regularly scan for vulnerabilities and implement robust access controls. Prioritize patching and network segmentation for enhanced security posture.

## Remediation

[INTERNET_EXPOSURE] Restrict access to the AWS EC2 instance by configuring Security group rules Sign in to AWS Console Navigate to EC2 Dashboard Identify the reported EC2 instances that you want to restrict public access Go to the 'Security' tab For each security group listed under the 'Security group' section Select 'Edit inbound rules' Update inbound rules that allow unrestricted access (0.0.0.0/0) such that CIDR range 0.0.0.0/0 do not exists Click 'Save rules' to apply the changes [VULNERABILITY] Identify and access the reported resource affected by CVE-2022-24348 Perform thorough backups of software configurations and data before applying updates Refer below given URL to obtain more details on the vulnerability and fix https://nvd.nist.gov/vuln/detail/CVE-2022-24348
