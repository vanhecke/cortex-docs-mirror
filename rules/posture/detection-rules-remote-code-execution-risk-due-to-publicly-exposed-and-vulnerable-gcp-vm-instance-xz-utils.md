# Remote code execution risk due to publicly exposed and vulnerable GCP VM instance (XZ Utils Backdoor, CVE-2024-3094)
Sev: Critical
Type: Detection
Cat: POSTURE
Module: CSPM
Assets: GOOGLE_COMPUTE_ENGINE_VM_INSTANCE
Clouds: GCP
FID: 60001357
FType: Remote code execution risk due to publicly exposed and vulnerable GCP VM instance (XZ Utils Backdoor, CVE-2024-3094)
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/remote-code-execution-risk-due-to-publicly-exposed-and-vulnerable-gcp-vm-instance-xz-utils

## Description

Publicly exposed GCP VMs with the XZ Utils backdoor (CVE-2024-3094) pose a significant remote code execution risk. Attackers can exploit this vulnerability to gain unauthorized access and control. Exploitation involves attackers leveraging the vulnerability in XZ Utils versions 5.6.0 and 5.6.1 on publicly accessible GCP VMs. Successful exploitation grants complete system control, enabling data theft, privilege escalation, and further lateral movement within the cloud environment. This significantly increases the risk of a compromised system. Mitigation involves immediately updating XZ Utils to a patched version (5.6.2 or later). Regular patching and vulnerability scanning are crucial best practices to prevent such exposures. Restricting network access to GCP VMs using firewalls and implementing least privilege principles minimizes the attack surface. To prevent future occurrences, enforce a strict patching schedule for all software. Regularly scan for vulnerabilities and promptly address any identified weaknesses. Immediately revoke 'compute.instances.get' permission for any suspected compromised VM.

## Remediation

[Internet Exposure] Restrict Internet exposure of reported VM instance based on your business requirement by modifying VPC firewall rules to the trusted IP address. To modify VPC firewall rules, Login to GCP Console Go to 'VM instance' Identify the VM instance that you want to restrict access to Internet Update VPC firewall rule that allow Internet access (0.0.0.0/0) to trusted IP address Refer to the following links for detailed steps to modify VPC firewall rules, To list VPC firewall rules for a network interface of a VM instance https://cloud.google.com/firewall/docs/using-firewalls#listing-rules-vm To Update VPC firewall rules https://cloud.google.com/firewall/docs/using-firewalls#updating_firewall_rules NOTE: When modifying Network security group rules, make sure that you don't lock yourself out of the instances. Always have a rule that allows you to access them for management purposes. [Vulnerability] To patch or update vulnerable Software for Version 5.6.0 to 5.6.1 Refer below given URL to obtain more details on the vulnerability and fix, https://nvd.nist.gov/vuln/detail/CVE-2024-3094
