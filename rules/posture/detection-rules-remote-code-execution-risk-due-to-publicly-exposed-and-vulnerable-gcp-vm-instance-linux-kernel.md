# Remote code execution risk due to publicly exposed and vulnerable GCP VM instance [Linux Kernel, CVE-2022-47939]
Sev: High
Type: Detection
Cat: POSTURE
Module: CSPM
Assets: GOOGLE_COMPUTE_ENGINE_VM_INSTANCE
Clouds: GCP
FID: 60001086
FType: Remote code execution risk due to publicly exposed and vulnerable GCP VM instance [Linux Kernel, CVE-2022-47939]
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/remote-code-execution-risk-due-to-publicly-exposed-and-vulnerable-gcp-vm-instance-linux-kernel

## Description

Publicly accessible GCP Virtual Machines (VMs) with the Linux kernel vulnerability CVE-2022-47939 allow attackers to execute arbitrary code. This poses a significant risk of data breaches, system compromise, and unauthorized data manipulation. Attackers could exploit this attack path by leveraging the publicly exposed VM and the known vulnerability (CVE-2022-47939) to gain unauthorized remote code execution. Successful exploitation could lead to complete system control, data exfiltration, and service disruption. Mitigate this risk by immediately patching the vulnerable Linux kernel to address CVE-2022-47939. Restrict network access to the VM, ensuring only authorized internal networks can communicate with it. This prevents external access to the vulnerable service and minimizes the attack surface. To avoid future occurrences, enforce least privilege access for all VMs. Regularly update and patch the operating systems and applications on all VMs. Implement robust network segmentation to further limit the impact of potential breaches.

## Remediation

[INTERNET_EXPOSURE] Restrict access to GCP VM instance by modifying VPC Firewall rules Log in to the GCP console Navigate to the Compute Engine dashboard Identify the reported VM instance that you want to restrict public access Under 'Network interfaces' section, click on the resource mentioned under 'Network' In 'VPC network details' page, go to 'FIREWALLS' tab Click on the firewall rules that allow unrestricted access (0.0.0.0/0) Select 'EDIT' under 'Source IPv4 ranges' remove (0.0.0.0/0) and add to the trusted IP address Click 'Save rules' to apply the changes [VULNERABILITY] Identify and access the reported resource affected by CVE-2022-47939 Perform thorough backups of software configurations and data before applying updates Refer below given URL to obtain more details on the vulnerability and fix https://nvd.nist.gov/vuln/detail/CVE-2022-47939
