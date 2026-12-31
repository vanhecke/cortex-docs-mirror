# Remote Code Execution (RCE) risk due to publicly exposed GCP VM instance with Probllama vulnerability (Ollama, CVE-2024-37032)
Sev: Critical
Type: Detection
Cat: POSTURE
Module: CSPM
Assets: GOOGLE_COMPUTE_ENGINE_VM_INSTANCE
Clouds: GCP
FID: 60001409
FType: Remote Code Execution (RCE) risk due to publicly exposed GCP VM instance with Probllama vulnerability (Ollama, CVE-2024-37032)
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/remote-code-execution-rce-risk-due-to-publicly-exposed-gcp-vm-instance-with-probllama

## Description

Publicly accessible GCP VMs with the Probllama vulnerability ('CVE-2024-37032') pose a significant Remote Code Execution (RCE) risk. Attackers can exploit this vulnerability to gain unauthorized access and control of the affected VM. Exploitation involves uploading a malicious file via Ollama's file upload feature, leveraging the path traversal flaw to execute arbitrary code. A publicly exposed VM eliminates the need for network penetration, significantly increasing the likelihood of successful compromise and potential data breaches or system disruption. Mitigation involves immediately patching the Ollama application to address 'CVE-2024-37032'. Restricting network access to the VM, using firewall rules to block inbound connections except for explicitly allowed traffic, is crucial. Regular security patching and vulnerability scanning are essential best practices. To prevent future occurrences, enforce least privilege access, regularly update software, and implement robust intrusion detection and response systems. Immediately patch the vulnerability and restrict network access to the affected VM.

## Remediation

[Internet Exposure] Restrict Internet exposure of reported VM instance based on your business requirements by modifying VPC firewall rules to the trusted IP address, To modify VPC firewall rules, Login to GCP Console Go to 'VM instance' Identify the VM instance that you want to restrict access to the Internet Update VPC firewall rule that allows Internet access (0.0.0.0/0) to trusted IP address Refer following links for detailed steps to modify VPC firewall rules, To list VPC firewall rules for a network interface of a VM instance https://cloud.google.com/firewall/docs/using-firewalls#listing-rules-vm To Update VPC firewall rules https://cloud.google.com/firewall/docs/using-firewalls#updating_firewall_rules NOTE: When modifying VPC firewall group rules, ensure you don't lock yourself out of the instances. Always have a rule that allows you to access them for management purposes. [VULNERABILITY] Identify and access the reported resource affected by CVE-2024-37032 Perform thorough backups of software configurations and data before applying updates Refer to given URL to obtain more details on the vulnerability and fix https://nvd.nist.gov/vuln/detail/CVE-2024-37032
