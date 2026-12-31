# Remote code execution risk due to publicly exposed and vulnerable GCP VM instance (Apache APISIX, CVE-2022-24112)
Sev: Critical
Type: Detection
Cat: POSTURE
Module: CSPM
Assets: GOOGLE_COMPUTE_ENGINE_VM_INSTANCE
Clouds: GCP
FID: 60001314
FType: Remote code execution risk due to publicly exposed and vulnerable GCP VM instance (Apache APISIX, CVE-2022-24112)
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/remote-code-execution-risk-due-to-publicly-google-compute-engine-vm-instance-a033c548

## Description

Publicly exposed GCP VM instances running vulnerable Apache APISIX (CVE-2022-24112) pose a significant remote code execution risk. Attackers can exploit this vulnerability to gain unauthorized access and control. Exploitation occurs when an attacker leverages the CVE-2022-24112 vulnerability in Apache APISIX, which is publicly accessible due to improper network configuration of the GCP VM instance. Successful exploitation grants the attacker complete control, enabling data theft, privilege escalation, and lateral movement within the organization's infrastructure. This compromises confidentiality, integrity, and availability. Mitigation involves immediately patching the Apache APISIX application to address CVE-2022-24112. Restricting network access to the VM instance, only allowing necessary traffic via firewall rules, is crucial. Regular security patching and vulnerability scanning should be implemented as best practices. To prevent future occurrences, enforce principle of least privilege, implement robust network segmentation, and regularly scan for vulnerabilities. Prioritize patching and immediately remediate any identified vulnerabilities.

## Remediation

[INTERNET_EXPOSURE] Restrict access to GCP VM instance by modifying VPC Firewall rules Log in to the GCP console Navigate to the Compute Engine dashboard Identify the reported VM instance that you want to restrict public access Under 'Network interfaces' section, click on the resource mentioned under 'Network' In 'VPC network details' page, go to 'FIREWALLS' tab Click on the firewall rules that allow unrestricted access (0.0.0.0/0) Select 'EDIT' under 'Source IPv4 ranges' remove (0.0.0.0/0) and add to the trusted IP address Click 'Save rules' to apply the changes [VULNERABILITY] Identify and access the reported resource affected by CVE-2022-24112 Perform thorough backups of software configurations and data before applying updates Refer below given URL to obtain more details on the vulnerability and fix https://nvd.nist.gov/vuln/detail/CVE-2022-24112
