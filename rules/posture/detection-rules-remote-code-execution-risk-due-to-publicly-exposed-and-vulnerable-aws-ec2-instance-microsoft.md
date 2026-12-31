# Remote code execution risk due to publicly exposed and vulnerable AWS EC2 instance (Microsoft Message Queuing (MSMQ), CVE-2023-21554)
Sev: Critical
Type: Detection
Cat: POSTURE
Module: CSPM
Assets: EC2_INSTANCE
Clouds: AWS
FID: 60001336
FType: Remote code execution risk due to publicly exposed and vulnerable AWS EC2 instance (Microsoft Message Queuing (MSMQ), CVE-2023-21554)
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/remote-code-execution-risk-due-to-publicly-exposed-and-vulnerable-aws-ec2-instance-microsoft

## Description

Publicly exposed AWS EC2 instances with the vulnerable Microsoft Message Queuing (MSMQ) service (CVE-2023-21554) pose a significant remote code execution risk. Attackers can exploit this vulnerability to gain unauthorized access and control of the affected system. An attacker could scan for publicly accessible EC2 instances running vulnerable MSMQ services. Successful exploitation of CVE-2023-21554 allows arbitrary code execution, potentially leading to data breaches, privilege escalation, and lateral movement within the organization's infrastructure. This compromises confidentiality, integrity, and availability of systems and data. Mitigation involves immediately patching the vulnerable MSMQ service to the latest version. Ensure that the EC2 instance is not publicly accessible; configure security groups to restrict inbound traffic to only necessary ports and IP addresses. Regularly scan for vulnerabilities and implement a robust patch management process. To prevent future occurrences, enforce least privilege access, regularly update software, and implement strong network segmentation. Immediately patch the vulnerable service and restrict public access to the EC2 instance using appropriate security group rules.

## Remediation

[INTERNET_EXPOSURE] Restrict access to the AWS EC2 instance by configuring Security group rules Sign in to AWS Console Navigate to EC2 Dashboard Identify the reported EC2 instances that you want to restrict public access Go to the 'Security' tab For each security group listed under the 'Security group' section Select 'Edit inbound rules' Update inbound rules that allow unrestricted access (0.0.0.0/0) such that CIDR range 0.0.0.0/0 do not exists Click 'Save rules' to apply the changes [VULNERABILITY] Identify and access the reported resource affected by CVE-2023-21554 Perform thorough backups of software configurations and data before applying updates Refer below given URL to obtain more details on the vulnerability and fix https://nvd.nist.gov/vuln/detail/CVE-2023-21554
