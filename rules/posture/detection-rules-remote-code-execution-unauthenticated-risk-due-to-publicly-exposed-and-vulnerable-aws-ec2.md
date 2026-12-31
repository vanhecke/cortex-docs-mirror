# Remote Code Execution (Unauthenticated) risk due to publicly exposed and vulnerable AWS EC2 instance (Apache HugeGraph-Server, CVE-2024-27348)
Sev: Critical
Type: Detection
Cat: POSTURE
Module: CSPM
Assets: EC2_INSTANCE
Clouds: AWS
FID: 60001395
FType: Remote Code Execution (Unauthenticated) risk due to publicly exposed and vulnerable AWS EC2 instance (Apache HugeGraph-Server, CVE-2024-27348)
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/remote-code-execution-unauthenticated-risk-due-to-publicly-exposed-and-vulnerable-aws-ec2

## Description

Publicly exposed AWS EC2 instances running vulnerable Apache HugeGraph-Server versions (before 1.3.0) are susceptible to unauthenticated remote code execution (RCE) via CVE-2024-27348. An attacker could exploit this vulnerability by injecting malicious Groovy code through unvalidated user input. Attackers can leverage this vulnerability by sending crafted requests to the publicly accessible instance. Successful exploitation grants complete control of the EC2 instance, potentially enabling data exfiltration, lateral movement within the network, and disruption of services. This poses significant risks including data breaches, service outages, and reputational damage. Mitigation involves updating Apache HugeGraph-Server to version 1.3.0 or later. Restricting network access to the EC2 instance using security groups, only allowing necessary traffic, is crucial. Regularly patching and implementing least privilege principles, including revoking unnecessary permissions, are vital security best practices. Immediately update Apache HugeGraph-Server to version 1.3.0 or higher. Configure security groups to block all inbound traffic except for essential services. Regularly review and update security groups and ensure principle of least privilege is applied to all AWS resources.

## Remediation

[Internet Exposure] Restrict Internet exposure of reported EC2 Instances based on your business requirement by modifying Security group rules to the trusted IP address To modify Security Group rules, Sign in to AWS Console Navigate to EC2 Dashboard Identify the EC2 instances that you want to restrict access to Internet Click on Security Group attached to the instance Update inbound rules that allow Internet access (0.0.0.0/0) to the trusted IP address Refer to the following link for detailed steps to modify security group rules, https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/working-with-security-groups.html#updating-security-group-rules NOTE: When modifying Security group rules, make sure that you don't lock yourself out of the instances. Always have a rule that allows you to access them for management purposes. [Vulnerability] To patch or update the vulnerable software refer to https://nvd.nist.gov/vuln/detail/CVE-2024-27348
