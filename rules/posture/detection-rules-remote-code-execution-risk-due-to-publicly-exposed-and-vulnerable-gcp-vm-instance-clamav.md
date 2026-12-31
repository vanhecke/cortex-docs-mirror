# Remote code execution risk due to publicly exposed and vulnerable GCP VM instance [ClamAV, CVE-2023-20032]
Sev: High
Type: Detection
Cat: POSTURE
Module: CSPM
Assets: GOOGLE_COMPUTE_ENGINE_VM_INSTANCE
Clouds: GCP
FID: 60001087
FType: Remote code execution risk due to publicly exposed and vulnerable GCP VM instance [ClamAV, CVE-2023-20032]
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/remote-code-execution-risk-due-to-publicly-exposed-and-vulnerable-gcp-vm-instance-clamav

## Description

Publicly accessible Google Cloud Platform (GCP) virtual machine (VM) instances with the ClamAV vulnerability (CVE-2023-20032) pose a significant remote code execution risk. Attackers can exploit this vulnerability to gain unauthorized access and control over the affected VM. This allows them to execute arbitrary code, potentially leading to data breaches, system compromise, or malicious activity. Attackers might scan for publicly exposed VMs and identify those running vulnerable ClamAV versions. Exploiting CVE-2023-20032 allows attackers to execute malicious code remotely, granting them full control over the compromised system and potentially accessing sensitive data stored within the VM. Data exfiltration, service disruption, and further lateral movement within the cloud environment are all potential consequences. Mitigation involves promptly patching the vulnerable ClamAV installation on the affected VMs to the latest version. This is the most effective way to eliminate the exploitability of CVE-2023-20032. Additionally, ensure proper network segmentation and access control lists ('compute.setIamPolicy') are implemented to restrict public access to only necessary resources. Regular vulnerability scanning and patching should be part of your security hygiene. Immediately patch the vulnerable ClamAV software to the latest version. Restrict public access to the VM instance by using appropriate firewall rules ('compute.firewalls.create'). Implement robust vulnerability management practices to promptly identify and remediate security flaws.

## Remediation

[INTERNET_EXPOSURE] Restrict access to GCP VM instance by modifying VPC Firewall rules Log in to the GCP console Navigate to the Compute Engine dashboard Identify the reported VM instance that you want to restrict public access Under 'Network interfaces' section, click on the resource mentioned under 'Network' In 'VPC network details' page, go to 'FIREWALLS' tab Click on the firewall rules that allow unrestricted access (0.0.0.0/0) Select 'EDIT' under 'Source IPv4 ranges' remove (0.0.0.0/0) and add to the trusted IP address Click 'Save rules' to apply the changes [VULNERABILITY] Identify and access the reported resource affected by CVE-2023-20032 Perform thorough backups of software configurations and data before applying updates Refer below given URL to obtain more details on the vulnerability and fix https://nvd.nist.gov/vuln/detail/CVE-2023-20032
