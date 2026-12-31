# Remote code execution risk due to publicly exposed and vulnerable GCP VM instance (Samba, CVE-2021-44142)
Sev: High
Type: Detection
Cat: POSTURE
Module: CSPM
Assets: GOOGLE_COMPUTE_ENGINE_VM_INSTANCE
Clouds: GCP
FID: 60001347
FType: Remote code execution risk due to publicly exposed and vulnerable GCP VM instance (Samba, CVE-2021-44142)
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/remote-code-execution-risk-due-to-publicly-exposed-and-vulnerable-gcp-vm-instance-samba

## Description

Publicly exposed GCP VM instances with the Samba vulnerability (CVE-2021-44142) pose a significant remote code execution risk. Attackers can exploit this vulnerability to gain unauthorized access and control of the system. Exploitation occurs when an attacker leverages the CVE-2021-44142 vulnerability in the publicly accessible Samba service running on the VM. This allows arbitrary code execution, potentially leading to data breaches, privilege escalation, and further lateral movement within the cloud environment. Mitigation involves immediately patching the Samba service to address CVE-2021-44142. Restricting network access to the VM instance using 'firewall rules' and implementing robust security group configurations, only allowing necessary traffic, is crucial. Regular vulnerability scanning and patching are essential best practices. To prevent future occurrences, proactively patch all software, regularly scan for vulnerabilities, and enforce least privilege 'permissions'. Implement strong network segmentation and regularly review network access controls.

## Remediation

[INTERNET_EXPOSURE] Restrict access to GCP VM instance by modifying VPC Firewall rules Log in to the GCP console Navigate to the Compute Engine dashboard Identify the reported VM instance that you want to restrict public access Under 'Network interfaces' section, click on the resource mentioned under 'Network' In 'VPC network details' page, go to 'FIREWALLS' tab Click on the firewall rules that allow unrestricted access (0.0.0.0/0) Select 'EDIT' under 'Source IPv4 ranges' remove (0.0.0.0/0) and add to the trusted IP address Click 'Save rules' to apply the changes [VULNERABILITY] Identify and access the reported resource affected by CVE-2021-44142 Perform thorough backups of software configurations and data before applying updates Refer below given URL to obtain more details on the vulnerability and fix https://nvd.nist.gov/vuln/detail/CVE-2021-44142
