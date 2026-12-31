# Privilege escalation risk due to publicly exposed and vulnerable GCP VM instance [Linux Kernel, CVE-2022-0847]
Sev: High
Type: Detection
Cat: POSTURE
Module: CSPM
Assets: GOOGLE_COMPUTE_ENGINE_VM_INSTANCE
Clouds: GCP
FID: 60001093
FType: Privilege escalation risk due to publicly exposed and vulnerable GCP VM instance [Linux Kernel, CVE-2022-0847]
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/privilege-escalation-risk-due-to-publicly-exposed-and-vulnerable-gcp-vm-instance-linux-kernel

## Description

Publicly exposed Google Cloud Platform (GCP) virtual machine (VM) instances running vulnerable Linux kernels (CVE-2022-0847) pose a significant privilege escalation risk. Attackers can exploit this vulnerability to gain unauthorized root access. Exploitation involves scanning for publicly accessible VMs with the vulnerable kernel. Successful exploitation grants attackers complete control, enabling data theft, system manipulation, or further lateral movement within the GCP environment. This risk is heightened by the public exposure, eliminating the need for initial network penetration. Mitigation involves patching the vulnerable kernel to the latest version. This directly addresses the CVE-2022-0847 vulnerability, eliminating the primary attack vector. Ensure all necessary security updates are applied promptly and regularly. Implement robust network segmentation to limit the blast radius of any successful compromise. To prevent future occurrences, restrict public access to GCP VMs. Use network firewalls to control inbound and outbound traffic, limiting access only to necessary ports and IP addresses. Regular security scanning and vulnerability assessments are crucial for proactive risk identification.

## Remediation

[INTERNET_EXPOSURE] Restrict access to GCP VM instance by modifying VPC Firewall rules Log in to the GCP console Navigate to the Compute Engine dashboard Identify the reported VM instance that you want to restrict public access Under 'Network interfaces' section, click on the resource mentioned under 'Network' In 'VPC network details' page, go to 'FIREWALLS' tab Click on the firewall rules that allow unrestricted access (0.0.0.0/0) Select 'EDIT' under 'Source IPv4 ranges' remove (0.0.0.0/0) and add to the trusted IP address Click 'Save rules' to apply the changes [VULNERABILITY] Identify and access the reported resource affected by CVE-2022-0847 Perform thorough backups of software configurations and data before applying updates Refer below given URL to obtain more details on the vulnerability and fix https://nvd.nist.gov/vuln/detail/CVE-2022-0847
