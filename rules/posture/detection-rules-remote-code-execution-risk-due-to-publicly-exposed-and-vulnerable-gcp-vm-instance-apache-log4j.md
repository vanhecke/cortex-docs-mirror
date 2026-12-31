# Remote code execution risk due to publicly exposed and vulnerable GCP VM instance (Apache Log4j, CVE-2021-44832)
Sev: High
Type: Detection
Cat: POSTURE
Module: CSPM
Assets: GOOGLE_COMPUTE_ENGINE_VM_INSTANCE
Clouds: GCP
FID: 60001335
FType: Remote code execution risk due to publicly exposed and vulnerable GCP VM instance (Apache Log4j, CVE-2021-44832)
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/remote-code-execution-risk-due-to-publicly-exposed-and-vulnerable-gcp-vm-instance-apache-log4j

## Description

Publicly exposed GCP VM instances with the Apache Log4j vulnerability (CVE-2021-44832) pose a significant remote code execution risk. Attackers can exploit this vulnerability by sending a specially crafted request to the exposed instance. Successful exploitation grants attackers complete control, enabling data breaches, privilege escalation, and lateral movement within the cloud environment. This risk leads to potential financial losses and reputational damage. Mitigation involves immediately patching the vulnerable instances with the latest security updates. Regularly scan for vulnerabilities and enforce strong network security policies, including firewalls and intrusion detection systems. To prevent future occurrences, implement a robust vulnerability management program, including automated patching and regular security assessments. Restrict public access to only essential services and utilize least privilege principles for all accounts.

## Remediation

[INTERNET_EXPOSURE] Restrict access to GCP VM instance by modifying VPC Firewall rules Log in to the GCP console Navigate to the Compute Engine dashboard Identify the reported VM instance that you want to restrict public access Under 'Network interfaces' section, click on the resource mentioned under 'Network' In 'VPC network details' page, go to 'FIREWALLS' tab Click on the firewall rules that allow unrestricted access (0.0.0.0/0) Select 'EDIT' under 'Source IPv4 ranges' remove (0.0.0.0/0) and add to the trusted IP address Click 'Save rules' to apply the changes [VULNERABILITY] Identify and access the reported resource affected by CVE-2021-44832 Perform thorough backups of software configurations and data before applying updates Refer below given URL to obtain more details on the vulnerability and fix https://nvd.nist.gov/vuln/detail/CVE-2021-44832
