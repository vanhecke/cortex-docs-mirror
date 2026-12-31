# Remote code execution risk due to publicly exposed and vulnerable GCP VM instance (OpenSSH, CVE-2023-38408)
Sev: High
Type: Detection
Cat: POSTURE
Module: CSPM
Assets: GOOGLE_COMPUTE_ENGINE_VM_INSTANCE
Clouds: GCP
FID: 60001323
FType: Remote code execution risk due to publicly exposed and vulnerable GCP VM instance (OpenSSH, CVE-2023-38408)
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/remote-code-execution-risk-due-to-publicly-exposed-and-vulnerable-gcp-vm-instance-openssh

## Description

Publicly exposed Google Cloud Platform (GCP) virtual machine (VM) instances with the vulnerable OpenSSH daemon (CVE-2023-38408) present a critical remote code execution risk. Attackers can exploit this vulnerability to gain unauthorized access and control of the system. Attackers might scan for publicly accessible VMs and exploit the OpenSSH vulnerability using readily available tools. Successful exploitation grants complete control, enabling data exfiltration, lateral movement within the GCP environment, and potential disruption of services. This compromises confidentiality, integrity, and availability. Mitigate this risk by immediately patching the vulnerable OpenSSH daemon to the latest version. Ensure all GCP VMs have appropriate firewall rules restricting inbound SSH connections to only authorized IP addresses or VPNs. Regularly update all software and apply security patches. Restrict 'compute.instances.setMetadata' and 'compute.instances.get' permissions to only authorized users. Prioritize patching the vulnerable OpenSSH daemon and enforcing strict network access controls. Implement robust vulnerability scanning and penetration testing.

## Remediation

[INTERNET_EXPOSURE] Restrict access to GCP VM instance by modifying VPC Firewall rules Log in to the GCP console Navigate to the Compute Engine dashboard Identify the reported VM instance that you want to restrict public access Under 'Network interfaces' section, click on the resource mentioned under 'Network' In 'VPC network details' page, go to 'FIREWALLS' tab Click on the firewall rules that allow unrestricted access (0.0.0.0/0) Select 'EDIT' under 'Source IPv4 ranges' remove (0.0.0.0/0) and add to the trusted IP address Click 'Save rules' to apply the changes [VULNERABILITY] Identify and access the reported resource affected by CVE-2023-38408 Perform thorough backups of software configurations and data before applying updates Refer below given URL to obtain more details on the vulnerability and fix https://nvd.nist.gov/vuln/detail/CVE-2023-38408
