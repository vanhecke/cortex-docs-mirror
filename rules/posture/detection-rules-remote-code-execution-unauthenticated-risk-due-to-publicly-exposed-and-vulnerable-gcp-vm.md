# Remote Code Execution (Unauthenticated) risk due to publicly exposed and vulnerable GCP VM (Apache HugeGraph-Server, CVE-2024-27348)
Sev: Critical
Type: Detection
Cat: POSTURE
Module: CSPM
Assets: GOOGLE_COMPUTE_ENGINE_VM_INSTANCE
Clouds: GCP
FID: 60001397
FType: Remote Code Execution (Unauthenticated) risk due to publicly exposed and vulnerable GCP VM (Apache HugeGraph-Server, CVE-2024-27348)
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/remote-code-execution-unauthenticated-risk-due-to-publicly-exposed-and-vulnerable-gcp-vm

## Description

Publicly exposed GCP VMs running vulnerable Apache HugeGraph-Server versions (prior to 1.3.0) with the remote code execution vulnerability (CVE-2024-27348) pose a significant security risk. Attackers can exploit this unauthenticated vulnerability by injecting malicious Groovy code via improperly sanitized user input. Successful exploitation grants complete control over the compromised VM, potentially enabling lateral movement to other resources within the GCP environment. This jeopardizes data confidentiality, integrity, and availability, leading to potential financial losses and reputational damage. Mitigation involves updating Apache HugeGraph-Server to version 1.3.0 or later. This addresses the underlying vulnerability, preventing malicious code injection. Additionally, ensure the GCP VM is not publicly accessible by configuring appropriate firewall rules and network security groups, restricting inbound connections to only necessary ports and IP addresses. Immediately patch the vulnerable Apache HugeGraph-Server instances to version 1.3.0 or later. Simultaneously, restrict network access to the affected VM by implementing proper firewall rules, removing unnecessary public IP addresses, and limiting access to authorized networks.

## Remediation

[Internet Exposure] Restrict Internet exposure of reported VM instance based on your business requirement by modifying VPC firewall rules to the trusted IP address, To modify VPC firewall rules, Login to GCP Console Go to 'VM instance' Identify the VM instance that you want to restrict access to Internet Update VPC firewall rule that allow Internet access (0.0.0.0/0) to trusted IP address Refer following links for detailed steps to modify VPC firewall rules, To list VPC firewall rules for a network interface of a VM instance https://cloud.google.com/firewall/docs/using-firewalls#listing-rules-vm To Update VPC firewall rules https://cloud.google.com/firewall/docs/using-firewalls#updating_firewall_rules NOTE: When modifying VPC firewall group rules, make sure that you don't lock yourself out of the instances. Always have a rule that allows you to access them for management purposes. [Vulnerability] To patch or update the vulnerable software refer to https://nvd.nist.gov/vuln/detail/CVE-2024-27348
