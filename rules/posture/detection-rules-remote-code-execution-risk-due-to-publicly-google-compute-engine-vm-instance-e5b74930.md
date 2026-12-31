# Remote code execution risk due to publicly exposed and vulnerable GCP VM instance [Apache, CVE-2022-42889]
Sev: Critical
Type: Detection
Cat: POSTURE
Module: CSPM
Assets: GOOGLE_COMPUTE_ENGINE_VM_INSTANCE
Clouds: GCP
FID: 60001092
FType: Remote code execution risk due to publicly exposed and vulnerable GCP VM instance [Apache, CVE-2022-42889]
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/remote-code-execution-risk-due-to-publicly-google-compute-engine-vm-instance-e5b74930

## Description

Publicly exposed GCP VM instances with the Apache vulnerability (CVE-2022-42889) allow attackers to execute arbitrary code, resulting in significant security risks. Attackers can exploit this vulnerability by sending a specially crafted HTTP request to the vulnerable Apache server running on the publicly accessible VM. Successful exploitation grants the attacker complete control over the compromised system, potentially leading to data exfiltration, unauthorized modifications, or further lateral movement within the organization's infrastructure. This poses a severe risk to data confidentiality, integrity, and availability. Mitigation involves patching the vulnerable Apache server with the appropriate security update to address CVE-2022-42889. Furthermore, ensure the VM instance is not publicly accessible unless absolutely necessary; restrict access using appropriate firewall rules and only allow connections from trusted IP addresses or networks. Regular security patching and vulnerability scanning are also crucial. Immediately patch the Apache server and restrict public access to the VM instance using firewall rules. Implement a robust security posture, including regular vulnerability scanning and patching, to prevent future exposures.

## Remediation

[INTERNET_EXPOSURE] Restrict access to GCP VM instance by modifying VPC Firewall rules Log in to the GCP console Navigate to the Compute Engine dashboard Identify the reported VM instance that you want to restrict public access Under 'Network interfaces' section, click on the resource mentioned under 'Network' In 'VPC network details' page, go to 'FIREWALLS' tab Click on the firewall rules that allow unrestricted access (0.0.0.0/0) Select 'EDIT' under 'Source IPv4 ranges' remove (0.0.0.0/0) and add to the trusted IP address Click 'Save rules' to apply the changes [VULNERABILITY] Identify and access the reported resource affected by CVE-2022-42889 Perform thorough backups of software configurations and data before applying updates Refer below given URL to obtain more details on the vulnerability and fix https://nvd.nist.gov/vuln/detail/CVE-2022-42889
