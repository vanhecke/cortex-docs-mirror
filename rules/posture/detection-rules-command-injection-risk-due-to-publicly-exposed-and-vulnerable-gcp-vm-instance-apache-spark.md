# Command injection risk due to publicly exposed and vulnerable GCP VM instance (Apache Spark, CVE-2022-33891)
Sev: Critical
Type: Detection
Cat: POSTURE
Module: CSPM
Assets: GOOGLE_COMPUTE_ENGINE_VM_INSTANCE
Clouds: GCP
FID: 60001344
FType: Command injection risk due to publicly exposed and vulnerable GCP VM instance (Apache Spark, CVE-2022-33891)
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/command-injection-risk-due-to-publicly-exposed-and-vulnerable-gcp-vm-instance-apache-spark

## Description

Publicly exposed GCP Virtual Machines running Apache Spark with the CVE-2022-33891 command injection vulnerability pose a significant security risk. Attackers can exploit this vulnerability to gain unauthorized access and control. Attackers could exploit this attack path by leveraging the public exposure of the vulnerable GCP Virtual Machine to inject arbitrary commands. This could lead to complete system compromise, data breaches, privilege escalation, and lateral movement within the organization's infrastructure, resulting in financial losses and reputational damage. Mitigation involves immediately patching the Apache Spark application to address CVE-2022-33891. Restricting network access to the GCP Virtual Machine, by configuring appropriate firewall rules, is crucial to prevent external access and limit the attack surface. To prevent future occurrences, implement robust vulnerability scanning and patching processes. Regularly review and update firewall rules to minimize public exposure of critical systems. Prioritize patching known vulnerabilities promptly.

## Remediation

[INTERNET_EXPOSURE] Restrict access to GCP VM instance by modifying VPC Firewall rules Log in to the GCP console Navigate to the Compute Engine dashboard Identify the reported VM instance that you want to restrict public access Under 'Network interfaces' section, click on the resource mentioned under 'Network' In 'VPC network details' page, go to 'FIREWALLS' tab Click on the firewall rules that allow unrestricted access (0.0.0.0/0) Select 'EDIT' under 'Source IPv4 ranges' remove (0.0.0.0/0) and add to the trusted IP address Click 'Save rules' to apply the changes [VULNERABILITY] Identify and access the reported resource affected by CVE-2022-33891 Perform thorough backups of software configurations and data before applying updates Refer below given URL to obtain more details on the vulnerability and fix https://nvd.nist.gov/vuln/detail/CVE-2022-33891
