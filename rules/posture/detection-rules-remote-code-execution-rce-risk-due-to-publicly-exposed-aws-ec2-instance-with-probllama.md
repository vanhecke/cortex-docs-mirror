# Remote Code Execution (RCE) risk due to publicly exposed AWS EC2 instance with Probllama vulnerability (Ollama, CVE-2024-37032)
Sev: Critical
Type: Detection
Cat: POSTURE
Module: CSPM
Assets: EC2_INSTANCE
Clouds: AWS
FID: 60001407
FType: Remote Code Execution (RCE) risk due to publicly exposed AWS EC2 instance with Probllama vulnerability (Ollama, CVE-2024-37032)
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/remote-code-execution-rce-risk-due-to-publicly-exposed-aws-ec2-instance-with-probllama

## Description

Publicly accessible AWS EC2 instances with the Probllama vulnerability (CVE-2024-37032) risk remote code execution. Attackers can exploit this path traversal flaw to upload malicious files and execute arbitrary code. This poses a significant risk of system compromise and data breaches. An attacker could leverage the public exposure of the EC2 instance to easily access the vulnerable Ollama service. By uploading a specially crafted file, they could bypass directory restrictions and execute arbitrary commands, gaining complete control over the instance and potentially accessing sensitive data or using it as a launchpad for further attacks. Mitigation involves immediately restricting public access to the EC2 instance. Configure security groups to allow only necessary inbound traffic. Update Ollama to the latest version patching CVE-2024-37032 to eliminate the vulnerability. Regularly scan for vulnerabilities and promptly address them. To prevent future occurrences, enforce least privilege access control. Regularly review security group configurations and ensure only authorized traffic is allowed. Implement robust vulnerability management practices and use automated scanning tools. Immediately patch or remove vulnerable applications.

## Remediation

[INTERNET_EXPOSURE] Restrict Internet exposure of reported EC2 instances based on your business requirements by modifying security group rules to the trusted IP address Sign in to the AWS Console Navigate to EC2 Dashboard Identify the reported EC2 instances that you want to restrict public access Go to the 'Security' tab For each security group listed under the 'Security group' section Select 'Edit inbound rules' Update inbound rules that allow unrestricted access (0.0.0.0/0) such that the CIDR range 0.0.0.0/0 does not exist Click 'Save rules' to apply the changes [VULNERABILITY] Identify and access the reported resource affected by CVE-2024-37032 Perform thorough backups of software configurations and data before applying updates Refer to given URL to obtain more details on the vulnerability and fix https://nvd.nist.gov/vuln/detail/CVE-2024-37032
