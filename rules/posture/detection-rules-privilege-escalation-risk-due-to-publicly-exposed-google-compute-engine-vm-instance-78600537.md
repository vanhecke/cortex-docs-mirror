# Privilege escalation risk due to publicly exposed and vulnerable GCP VM instance [OpenSSL, CVE-2022-3602]
Sev: High
Type: Detection
Cat: POSTURE
Module: CSPM
Assets: GOOGLE_COMPUTE_ENGINE_VM_INSTANCE
Clouds: GCP
FID: 60001094
FType: Privilege escalation risk due to publicly exposed and vulnerable GCP VM instance [OpenSSL, CVE-2022-3602]
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/privilege-escalation-risk-due-to-publicly-exposed-google-compute-engine-vm-instance-78600537

## Description

Publicly exposed Google Cloud Platform (GCP) virtual machines (VMs) with the OpenSSL vulnerability (CVE-2022-3602) pose a significant privilege escalation risk. Attackers can exploit this vulnerability to gain elevated access, potentially compromising sensitive data and system control. An attacker could leverage this vulnerability by scanning for publicly accessible VMs and exploiting the known weakness in OpenSSL. Successful exploitation grants unauthorized 'read', 'write', and potentially 'execute' permissions, leading to data breaches, system hijacking, or further lateral movement within the GCP environment. Mitigation involves patching the vulnerable OpenSSL version on affected VMs to the latest version. This removes the exploitable vulnerability, preventing attackers from gaining unauthorized privileges. Regular security patching and vulnerability scanning are crucial for proactive defense. Immediately patch the vulnerable VMs. Implement strong network security controls, such as restricting public access to only necessary VMs and using firewalls to limit inbound traffic. Regular vulnerability scans and penetration testing help prevent similar exposures.

## Remediation

[INTERNET_EXPOSURE] Restrict access to GCP VM instance by modifying VPC Firewall rules Log in to the GCP console Navigate to the Compute Engine dashboard Identify the reported VM instance that you want to restrict public access Under 'Network interfaces' section, click on the resource mentioned under 'Network' In 'VPC network details' page, go to 'FIREWALLS' tab Click on the firewall rules that allow unrestricted access (0.0.0.0/0) Select 'EDIT' under 'Source IPv4 ranges' remove (0.0.0.0/0) and add to the trusted IP address Click 'Save rules' to apply the changes [VULNERABILITY] Identify and access the reported resource affected by CVE-2022-3602 Perform thorough backups of software configurations and data before applying updates Refer below given URL to obtain more details on the vulnerability and fix https://nvd.nist.gov/vuln/detail/CVE-2022-3602
