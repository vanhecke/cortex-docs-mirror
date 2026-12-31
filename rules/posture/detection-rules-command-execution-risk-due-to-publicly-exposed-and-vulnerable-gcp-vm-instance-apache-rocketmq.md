# Command execution risk due to publicly exposed and vulnerable GCP VM instance (Apache RocketMQ, CVE-2023-33246)
Sev: Critical
Type: Detection
Cat: POSTURE
Module: CSPM
Assets: GOOGLE_COMPUTE_ENGINE_VM_INSTANCE
Clouds: GCP
FID: 60001341
FType: Command execution risk due to publicly exposed and vulnerable GCP VM instance (Apache RocketMQ, CVE-2023-33246)
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/command-execution-risk-due-to-publicly-exposed-and-vulnerable-gcp-vm-instance-apache-rocketmq

## Description

Publicly exposed GCP Virtual Machines running vulnerable Apache RocketMQ instances (CVE-2023-33246) pose a significant command execution risk. Attackers could exploit this attack path by leveraging the publicly accessible nature of the Virtual Machine and the known vulnerability (CVE-2023-33246) in Apache RocketMQ. Successful exploitation allows arbitrary command execution, leading to potential system compromise, data breaches, privilege escalation, and lateral movement within the environment. This results in risks such as data loss, financial losses, reputational damage, and regulatory non-compliance. Mitigation involves immediately patching the Apache RocketMQ instances to address CVE-2023-33246. Restricting network access to the Virtual Machine, using security groups or firewall rules to only allow necessary traffic, is crucial. Regularly scanning for vulnerabilities and promptly patching identified weaknesses is also a best practice. To break the attack chain, immediately patch the vulnerable Apache RocketMQ instances. Restrict public network access to the affected Virtual Machine by configuring appropriate firewall rules. Implement robust vulnerability management practices including regular scanning and patching.

## Remediation

[INTERNET_EXPOSURE] Restrict access to GCP VM instance by modifying VPC Firewall rules Log in to the GCP console Navigate to the Compute Engine dashboard Identify the reported VM instance that you want to restrict public access Under 'Network interfaces' section, click on the resource mentioned under 'Network' In 'VPC network details' page, go to 'FIREWALLS' tab Click on the firewall rules that allow unrestricted access (0.0.0.0/0) Select 'EDIT' under 'Source IPv4 ranges' remove (0.0.0.0/0) and add to the trusted IP address Click 'Save rules' to apply the changes [VULNERABILITY] Identify and access the reported resource affected by CVE-2023-33246 Perform thorough backups of software configurations and data before applying updates Refer below given URL to obtain more details on the vulnerability and fix https://nvd.nist.gov/vuln/detail/CVE-2023-33246
