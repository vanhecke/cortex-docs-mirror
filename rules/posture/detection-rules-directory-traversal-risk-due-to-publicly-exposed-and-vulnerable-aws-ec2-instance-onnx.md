# Directory Traversal risk due to publicly exposed and vulnerable AWS EC2 instance (ONNX, CVE-2024-27318, CVE-2022-25882)
Sev: High
Type: Detection
Cat: POSTURE
Module: CSPM
Assets: EC2_INSTANCE
Clouds: AWS
FID: 60001358
FType: Directory Traversal risk due to publicly exposed and vulnerable AWS EC2 instance (ONNX, CVE-2024-27318, CVE-2022-25882)
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/directory-traversal-risk-due-to-publicly-exposed-and-vulnerable-aws-ec2-instance-onnx

## Description

Publicly exposed AWS EC2 instances with the ONNX vulnerability (CVE-2024-27318, CVE-2022-25882) risk unauthorized file access and system compromise. Attackers can exploit the directory traversal vulnerability in ONNX by sending crafted requests targeting the ‘external_data’ field. A successful attack on a publicly accessible EC2 instance could lead to data breaches, sensitive information disclosure, and complete system control. This poses a significant risk to confidentiality and integrity. Mitigate this risk by immediately patching the ONNX runtime to the latest version. Restrict network access to the EC2 instance, allowing only necessary inbound traffic using security groups. Regularly scan for vulnerabilities and implement robust intrusion detection systems. Implement least privilege access controls, regularly update software, and enforce strong input validation. Immediately patch affected EC2 instances and review security group configurations to ensure only authorized access.

## Remediation

[Internet Exposure] Restrict Internet exposure of reported EC2 Instances based on your business requirement by modifying Security groups rules to the trusted IP address To modify Security Groups rules, Sign in to AWS Console Navigate to EC2 Dashboard Identify the EC2 instances that you want to restrict access to Internet Click on Security Group attached to the instance Update inbound rules that allow Internet access (0.0.0.0/0) to the trusted IP address Refer following link for detailed steps to modify security group rules, https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/working-with-security-groups.html#updating-security-group-rules NOTE: When modifying Security groups rules, make sure that you don't lock yourself out of the instances. Always have a rule that allows you to access them for management purposes. [Vulnerability] To patch or update the vulnerable software refer to https://nvd.nist.gov/vuln/detail/CVE-2024-27318 https://nvd.nist.gov/vuln/detail/CVE-2022-25882
