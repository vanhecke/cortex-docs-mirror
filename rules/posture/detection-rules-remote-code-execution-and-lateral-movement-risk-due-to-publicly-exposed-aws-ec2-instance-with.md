# Remote code execution and lateral movement risk due to publicly exposed AWS EC2 instance with overly permissive IAM role and known exploitable vulnerability [libwebp, CVE-2023-4863]
Sev: High
Type: Detection
Cat: POSTURE
Module: CSPM
Assets: EC2_INSTANCE
Clouds: AWS
FID: 60001227
FType: Remote code execution and lateral movement risk due to publicly exposed AWS EC2 instance with overly permissive IAM role and known exploitable vulnerability [libwebp, CVE-2023-4863]
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/remote-code-execution-and-lateral-movement-risk-due-to-publicly-exposed-aws-ec2-instance-with

## Description

Publicly accessible AWS EC2 instances with overly permissive IAM roles, coupled with known vulnerabilities like CVE-2023-4863 (libwebp), create a significant risk of remote code execution and subsequent lateral movement. Attackers could exploit the public exposure to reach the vulnerable EC2 instance. Successful exploitation of CVE-2023-4863 would grant them code execution. Overly permissive IAM roles, then enable them to potentially compromise other resources within the AWS environment. This expands the attack surface and allows for further lateral movement. Mitigate this risk by immediately patching the libwebp vulnerability (CVE-2023-4863). Restrict the IAM role attached to the EC2 instance, removing unnecessary permissions . Finally, ensure the EC2 instance is not publicly accessible; use security groups to limit inbound traffic. This layered approach minimizes the attack surface. To prevent future occurrences, regularly patch systems, implement least privilege access for IAM roles, and enforce strict security group rules. Proactively scan for vulnerabilities and continuously monitor for unauthorized access attempts.

## Remediation

[INTERNET_EXPOSURE] Restrict access to the AWS EC2 instance by configuring Security group rules Sign in to AWS Console Navigate to EC2 Dashboard Identify the reported EC2 instances that you want to restrict public access Go to the 'Security' tab For each security group listed under the 'Security group' section Select 'Edit inbound rules' Update inbound rules that allow unrestricted access (0.0.0.0/0) such that CIDR range 0.0.0.0/0 do not exists Click 'Save rules' to apply the changes [PERMISSION] Remediation steps: Log in to the AWS console 2. Navigate to the EC2 instance 3. Find the role used by the EC2 instance 4. Navigate to the IAM service 5. Click on Roles 6. Choose the relevant role 7. Under 'Permissions policies', find the relevant policy according to the alert details and remove the risky actions [VULNERABILITY] Identify and access the reported resource affected by CVE-2023-4863 Perform thorough backups of software configurations and data before applying updates Refer below given URL to obtain more details on the vulnerability and fix https://nvd.nist.gov/vuln/detail/CVE-2023-4863
