# Remote code execution risk due to publicly exposed and vulnerable AWS EC2 instance (XZ Utils Backdoor, CVE-2024-3094)
Sev: Critical
Type: Detection
Cat: POSTURE
Module: CSPM
Assets: EC2_INSTANCE
Clouds: AWS
FID: 60001355
FType: Remote code execution risk due to publicly exposed and vulnerable AWS EC2 instance (XZ Utils Backdoor, CVE-2024-3094)
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/remote-code-execution-risk-due-to-publicly-exposed-and-vulnerable-aws-ec2-instance-xz-utils

## Description

Publicly exposed AWS EC2 instances vulnerable to the XZ Utils backdoor (CVE-2024-3094) pose a significant remote code execution risk. Attackers can exploit this vulnerability to gain unauthorized access. Exploitation involves attackers leveraging the vulnerability in XZ Utils versions 5.6.0 and 5.6.1, potentially bypassing SSH authentication. Successful exploitation grants complete control over the EC2 instance, enabling further lateral movement within the cloud environment and data breaches. The public exposure significantly increases the likelihood of successful attacks. Mitigation requires updating XZ Utils to a patched version (5.6.2 or later). This eliminates the backdoor, preventing unauthorized code execution. Additionally, ensure that EC2 instances are not publicly accessible unless explicitly required. Restrict access using security groups and only allow necessary inbound traffic. Immediately update XZ Utils to version 5.6.2 or later on affected EC2 instances. Restrict public access to the EC2 instance using appropriate security groups and network ACLs. Implement robust security monitoring to detect suspicious activity.

## Remediation

[Internet Exposure] Restrict Internet exposure of reported EC2 Instances based on your business requirement by modifying Security groups rules to the trusted IP address. To modify Security Groups rules, Sign in to AWS Console Navigate to EC2 Dashboard Identify the EC2 instances that you want to restrict access to Internet Click on Security Group attached to the instance Update inbound rules that allow Internet access (0.0.0.0/0) to the trusted IP address Refer to the following link for detailed steps to modify security group rules, https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/working-with-security-groups.html#updating-security-group-rules NOTE: When modifying Security groups rules, make sure that you don't lock yourself out of the instances. Always have a rule that allows you to access them for management purposes. [Vulnerability] To patch or update vulnerable Software for Version 5.6.0 to 5.6.1 Refer below given URL to obtain more details on the vulnerability and fix, https://nvd.nist.gov/vuln/detail/CVE-2024-3094
