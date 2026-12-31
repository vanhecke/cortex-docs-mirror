# Remote code execution risk due to publicly exposed and vulnerable GCP VM instance (Microsoft Message Queuing (MSMQ), CVE-2023-21554)
Sev: High
Type: Detection
Cat: POSTURE
Module: CSPM
Assets: GOOGLE_COMPUTE_ENGINE_VM_INSTANCE
Clouds: GCP
FID: 60001338
FType: Remote code execution risk due to publicly exposed and vulnerable GCP VM instance (Microsoft Message Queuing (MSMQ), CVE-2023-21554)
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/remote-code-execution-risk-due-to-publicly-exposed-and-vulnerable-gcp-vm-instance-microsoft

## Description

Publicly exposed GCP VMs with the vulnerable Microsoft Message Queuing (MSMQ) service (CVE-2023-21554) risk remote code execution. Attackers can exploit this vulnerability to compromise the system. Attackers may scan for publicly accessible VMs running MSMQ. Successful exploitation of CVE-2023-21554 grants attackers arbitrary code execution on the host, potentially leading to data breaches, privilege escalation, and further lateral movement within the cloud environment. This poses significant risks to data confidentiality, integrity, and availability. Mitigate this risk by immediately patching the MSMQ service with the relevant security update to address CVE-2023-21554. Restrict network access to the VM instance using appropriate firewall rules, ensuring only authorized traffic can reach it. This minimizes the attack surface and prevents unauthorized access. To prevent future occurrences, regularly update all software components on VMs. Implement a robust vulnerability management program, including automated patching and regular security scans. Restrict public access to only necessary services.

## Remediation

[INTERNET_EXPOSURE] Restrict access to GCP VM instance by modifying VPC Firewall rules Log in to the GCP console Navigate to the Compute Engine dashboard Identify the reported VM instance that you want to restrict public access Under 'Network interfaces' section, click on the resource mentioned under 'Network' In 'VPC network details' page, go to 'FIREWALLS' tab Click on the firewall rules that allow unrestricted access (0.0.0.0/0) Select 'EDIT' under 'Source IPv4 ranges' remove (0.0.0.0/0) and add to the trusted IP address Click 'Save rules' to apply the changes [VULNERABILITY] Identify and access the reported resource affected by CVE-2023-21554 Perform thorough backups of software configurations and data before applying updates Refer below given URL to obtain more details on the vulnerability and fix https://nvd.nist.gov/vuln/detail/CVE-2023-21554
