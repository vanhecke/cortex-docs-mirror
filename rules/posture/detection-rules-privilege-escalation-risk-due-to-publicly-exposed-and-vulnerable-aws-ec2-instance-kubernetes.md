# Privilege escalation risk due to publicly exposed and vulnerable AWS EC2 instance [Kubernetes, CVE-2022-2385]
Sev: High
Type: Detection
Cat: POSTURE
Module: CSPM
Assets: EC2_INSTANCE
Clouds: AWS
FID: 60001075
FType: Privilege escalation risk due to publicly exposed and vulnerable AWS EC2 instance [Kubernetes, CVE-2022-2385]
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/privilege-escalation-risk-due-to-publicly-exposed-and-vulnerable-aws-ec2-instance-kubernetes

## Description

Publicly accessible AWS EC2 instances running Kubernetes with the CVE-2022-2385 vulnerability pose a significant privilege escalation risk. Attackers can exploit this vulnerability to gain unauthorized access and control of the system. Exploitation involves attackers scanning for publicly exposed EC2 instances and leveraging the CVE-2022-2385 flaw. Successful exploitation grants elevated privileges, enabling data breaches, system manipulation, or further lateral movement within the environment. This risk is amplified by the public accessibility of the EC2 instance. Mitigate this risk by immediately restricting public access to the EC2 instance. Apply necessary security group rules to limit inbound and outbound traffic. Patch the Kubernetes cluster to address CVE-2022-2385, ensuring all nodes and containers are updated. Regular security patching and vulnerability scanning are crucial best practices. To prevent future occurrences, implement a robust security posture. Regularly scan for vulnerabilities, utilize least privilege access controls, and enforce strict network segmentation. Immediately revoke 'ec2:RunInstances' permission if unnecessary.

## Remediation

[INTERNET_EXPOSURE] Restrict access to the AWS EC2 instance by configuring Security group rules Sign in to AWS Console Navigate to EC2 Dashboard Identify the reported EC2 instances that you want to restrict public access Go to the 'Security' tab For each security group listed under the 'Security group' section Select 'Edit inbound rules' Update inbound rules that allow unrestricted access (0.0.0.0/0) such that CIDR range 0.0.0.0/0 do not exists Click 'Save rules' to apply the changes [VULNERABILITY] Identify and access the reported resource affected by CVE-2022-2385 Perform thorough backups of software configurations and data before applying updates Refer below given URL to obtain more details on the vulnerability and fix https://nvd.nist.gov/vuln/detail/CVE-2022-2385
