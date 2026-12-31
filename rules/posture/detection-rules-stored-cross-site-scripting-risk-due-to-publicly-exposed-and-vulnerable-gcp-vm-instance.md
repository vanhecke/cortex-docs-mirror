# Stored Cross Site scripting risk due to publicly exposed and vulnerable GCP VM instance [Jenkins, CVE-2023-27898]
Sev: High
Type: Detection
Cat: POSTURE
Module: CSPM
Assets: GOOGLE_COMPUTE_ENGINE_VM_INSTANCE
Clouds: GCP
FID: 60001091
FType: Stored Cross Site scripting risk due to publicly exposed and vulnerable GCP VM instance [Jenkins, CVE-2023-27898]
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/stored-cross-site-scripting-risk-due-to-publicly-exposed-and-vulnerable-gcp-vm-instance

## Description

Publicly exposed GCP VM instances running vulnerable Jenkins applications (CVE-2023-27898) risk stored cross-site scripting (XSS) attacks. Attackers can exploit this vulnerability by injecting malicious scripts into web applications hosted on these instances. Compromise occurs when an attacker leverages the public exposure to inject malicious scripts into a vulnerable Jenkins application. Successful exploitation allows attackers to steal session cookies, manipulate user data, and potentially gain unauthorized access to the system and its associated resources. This poses a significant risk to data confidentiality and integrity. Mitigation involves immediately patching the Jenkins application to address CVE-2023-27898. Restricting network access to the VM instance, using a firewall to block unauthorized inbound traffic, is crucial. Regular security updates and vulnerability scanning should be implemented as best practices. To prevent future occurrences, enforce least privilege 'network-admin' and 'compute-instance-admin' roles. Regularly scan for vulnerabilities, and implement a robust patching schedule. Immediately remediate identified vulnerabilities to break the attack chain.

## Remediation

[INTERNET_EXPOSURE] Restrict access to GCP VM instance by modifying VPC Firewall rules Log in to the GCP console Navigate to the Compute Engine dashboard Identify the reported VM instance that you want to restrict public access Under 'Network interfaces' section, click on the resource mentioned under 'Network' In 'VPC network details' page, go to 'FIREWALLS' tab Click on the firewall rules that allow unrestricted access (0.0.0.0/0) Select 'EDIT' under 'Source IPv4 ranges' remove (0.0.0.0/0) and add to the trusted IP address Click 'Save rules' to apply the changes [VULNERABILITY] Identify and access the reported resource affected by CVE-2023-27898 Perform thorough backups of software configurations and data before applying updates Refer below given URL to obtain more details on the vulnerability and fix https://nvd.nist.gov/vuln/detail/CVE-2023-27898
