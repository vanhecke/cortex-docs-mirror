# Command injection risk due to publicly exposed and vulnerable AWS EC2 instance (Apache Spark, CVE-2022-33891)
Sev: Critical
Type: Detection
Cat: POSTURE
Module: CSPM
Assets: EC2_INSTANCE
Clouds: AWS
FID: 60001342
FType: Command injection risk due to publicly exposed and vulnerable AWS EC2 instance (Apache Spark, CVE-2022-33891)
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/command-injection-risk-due-to-publicly-exposed-and-vulnerable-aws-ec2-instance-apache-spark

## Description

Publicly exposed AWS EC2 instances running vulnerable Apache Spark (CVE-2022-33891) pose a significant command injection risk. Attackers can exploit this vulnerability to execute arbitrary commands, leading to system compromise and data breaches. Attackers could exploit this attack path by leveraging the public exposure of the EC2 instance to inject malicious commands into the vulnerable Apache Spark application. This allows them to gain control of the host operating system, potentially accessing sensitive data, and moving laterally within the infrastructure. Data breaches, system compromise, and reputational damage are potential consequences. Mitigation involves immediately patching the Apache Spark application to address CVE-2022-33891. Restricting network access to the EC2 instance, only allowing traffic from authorized sources, is crucial to prevent unauthorized access. Regular security scanning and vulnerability management practices are essential for proactive threat detection and remediation. To prevent future occurrences, implement robust security controls. Regularly update software and enforce least privilege access. Employ intrusion detection and prevention systems, and monitor network traffic for suspicious activity. Restricting public access to the EC2 instance is paramount.

## Remediation

[INTERNET_EXPOSURE] Restrict access to the AWS EC2 instance by configuring Security group rules Sign in to AWS Console Navigate to EC2 Dashboard Identify the reported EC2 instances that you want to restrict public access Go to the 'Security' tab For each security group listed under the 'Security group' section Select 'Edit inbound rules' Update inbound rules that allow unrestricted access (0.0.0.0/0) such that CIDR range 0.0.0.0/0 do not exists Click 'Save rules' to apply the changes [VULNERABILITY] Identify and access the reported resource affected by CVE-2022-33891 Perform thorough backups of software configurations and data before applying updates Refer below given URL to obtain more details on the vulnerability and fix https://nvd.nist.gov/vuln/detail/CVE-2022-33891
