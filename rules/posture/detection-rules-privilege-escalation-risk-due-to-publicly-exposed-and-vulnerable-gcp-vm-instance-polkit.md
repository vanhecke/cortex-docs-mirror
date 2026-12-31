# Privilege Escalation risk due to publicly exposed and vulnerable GCP VM instance [Polkit, CVE-2021-4034]
Sev: High
Type: Detection
Cat: POSTURE
Module: CSPM
Assets: GOOGLE_COMPUTE_ENGINE_VM_INSTANCE
Clouds: GCP
FID: 60001090
FType: Privilege Escalation risk due to publicly exposed and vulnerable GCP VM instance [Polkit, CVE-2021-4034]
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/privilege-escalation-risk-due-to-publicly-exposed-and-vulnerable-gcp-vm-instance-polkit

## Description

Publicly exposed Google Cloud Platform (GCP) virtual machines (VMs) with the Polkit vulnerability (CVE-2021-4034) pose a significant privilege escalation risk. Attackers can exploit this vulnerability to gain elevated system privileges, potentially leading to unauthorized data access and modification. An attacker could leverage the public exposure of the VM to scan for and exploit the known vulnerability in Polkit. Successful exploitation grants the attacker elevated privileges, enabling them to execute arbitrary code with root privileges. This compromises the confidentiality, integrity, and availability of data and resources on the VM. Mitigation involves immediately patching the affected VMs with the necessary security updates to address CVE-2021-4034. Restricting network access to only authorized IP addresses or using virtual private clouds (VPCs) further reduces the attack surface. To prevent future occurrences, ensure timely patching of all software components. Regularly scan for vulnerabilities and implement robust network segmentation. Immediately patch the 'Polkit' vulnerability and restrict network access to the affected VM.

## Remediation

[INTERNET_EXPOSURE] Restrict access to GCP VM instance by modifying VPC Firewall rules Log in to the GCP console Navigate to the Compute Engine dashboard Identify the reported VM instance that you want to restrict public access Under 'Network interfaces' section, click on the resource mentioned under 'Network' In 'VPC network details' page, go to 'FIREWALLS' tab Click on the firewall rules that allow unrestricted access (0.0.0.0/0) Select 'EDIT' under 'Source IPv4 ranges' remove (0.0.0.0/0) and add to the trusted IP address Click 'Save rules' to apply the changes [VULNERABILITY] Identify and access the reported resource affected by CVE-2021-4034 Perform thorough backups of software configurations and data before applying updates Refer below given URL to obtain more details on the vulnerability and fix https://nvd.nist.gov/vuln/detail/CVE-2021-4034
