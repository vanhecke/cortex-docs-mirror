# Remote code execution risk due to publicly exposed and vulnerable GCP VM instance (Redis Servers in Debian Linux, CVE-2022-0543)
Sev: High
Type: Detection
Cat: POSTURE
Module: CSPM
Assets: GOOGLE_COMPUTE_ENGINE_VM_INSTANCE
Clouds: GCP
FID: 60001350
FType: Remote code execution risk due to publicly exposed and vulnerable GCP VM instance (Redis Servers in Debian Linux, CVE-2022-0543)
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/remote-code-execution-risk-due-to-publicly-exposed-and-vulnerable-gcp-vm-instance-redis-servers

## Description

Publicly exposed GCP VM instances running vulnerable Redis servers (Debian Linux, CVE-2022-0543) pose a significant remote code execution risk. Attackers can exploit this vulnerability to gain unauthorized access and control of the affected system. Exploitation could occur through a network scan identifying the publicly accessible Redis server. Successful exploitation grants attackers complete control, enabling data theft, privilege escalation, and lateral movement to compromise other resources within the GCP environment. This compromises data confidentiality, integrity, and availability. Mitigation involves immediately patching the vulnerable Redis server with the appropriate security updates to address CVE-2022-0543. Restricting network access to the VM instance, through firewalls or Virtual Private Cloud (VPC) configurations, is crucial to prevent external access. Regular security scans and vulnerability assessments are essential for proactive risk management. To prevent future occurrences, enforce least privilege access, regularly update software, and implement robust network segmentation. Immediately patch the identified vulnerability and restrict public access to the affected VM instance using 'compute.instances.setIamPolicy' to limit access.

## Remediation

[INTERNET_EXPOSURE] Restrict access to GCP VM instance by modifying VPC Firewall rules Log in to the GCP console Navigate to the Compute Engine dashboard Identify the reported VM instance that you want to restrict public access Under 'Network interfaces' section, click on the resource mentioned under 'Network' In 'VPC network details' page, go to 'FIREWALLS' tab Click on the firewall rules that allow unrestricted access (0.0.0.0/0) Select 'EDIT' under 'Source IPv4 ranges' remove (0.0.0.0/0) and add to the trusted IP address Click 'Save rules' to apply the changes [VULNERABILITY] Identify and access the reported resource affected by CVE-2022-0543 Perform thorough backups of software configurations and data before applying updates Refer below given URL to obtain more details on the vulnerability and fix https://nvd.nist.gov/vuln/detail/CVE-2022-0543
