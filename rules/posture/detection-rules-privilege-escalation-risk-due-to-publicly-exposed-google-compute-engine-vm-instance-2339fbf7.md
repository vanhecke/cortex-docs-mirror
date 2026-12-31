# Privilege Escalation risk due to publicly exposed and vulnerable GCP VM instance [OpenSSL, CVE-2022-3786]
Sev: High
Type: Detection
Cat: POSTURE
Module: CSPM
Assets: GOOGLE_COMPUTE_ENGINE_VM_INSTANCE
Clouds: GCP
FID: 60001089
FType: Privilege Escalation risk due to publicly exposed and vulnerable GCP VM instance [OpenSSL, CVE-2022-3786]
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/privilege-escalation-risk-due-to-publicly-exposed-google-compute-engine-vm-instance-2339fbf7

## Description

Publicly exposed Google Cloud Platform (GCP) virtual machine (VM) instances with the OpenSSL vulnerability 'CVE-2022-3786' pose a significant privilege escalation risk. Attackers can exploit this vulnerability to gain unauthorized elevated privileges on the affected VM. Attackers may leverage automated scanning tools to identify publicly accessible VMs with known vulnerabilities like 'CVE-2022-3786'. Successful exploitation grants attackers control, enabling data breaches, lateral movement within the GCP environment, and further compromise of sensitive resources. Mitigation involves promptly patching the OpenSSL vulnerability on all affected VMs by updating to the latest version. This eliminates the direct exploitation path for 'CVE-2022-3786'. Furthermore, ensure all VMs are appropriately configured with network firewalls to restrict public access, allowing only necessary inbound connections. Immediately patch the OpenSSL vulnerability using the available updates. Restrict public access to VMs by configuring appropriate network firewalls and access control lists. Regularly scan for vulnerabilities and promptly address any identified issues.

## Remediation

[INTERNET_EXPOSURE] Restrict access to GCP VM instance by modifying VPC Firewall rules Log in to the GCP console Navigate to the Compute Engine dashboard Identify the reported VM instance that you want to restrict public access Under 'Network interfaces' section, click on the resource mentioned under 'Network' In 'VPC network details' page, go to 'FIREWALLS' tab Click on the firewall rules that allow unrestricted access (0.0.0.0/0) Select 'EDIT' under 'Source IPv4 ranges' remove (0.0.0.0/0) and add to the trusted IP address Click 'Save rules' to apply the changes [VULNERABILITY] Identify and access the reported resource affected by CVE-2022-3786 Perform thorough backups of software configurations and data before applying updates Refer below given URL to obtain more details on the vulnerability and fix https://nvd.nist.gov/vuln/detail/CVE-2022-3786
