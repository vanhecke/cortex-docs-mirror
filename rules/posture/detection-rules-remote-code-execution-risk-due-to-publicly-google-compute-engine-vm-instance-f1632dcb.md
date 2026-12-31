# Remote code execution risk due to publicly exposed and vulnerable GCP VM instance (Apache Submarine, CVE-2023-46302)
Sev: High
Type: Detection
Cat: POSTURE
Module: CSPM
Assets: GOOGLE_COMPUTE_ENGINE_VM_INSTANCE
Clouds: GCP
FID: 60001332
FType: Remote code execution risk due to publicly exposed and vulnerable GCP VM instance (Apache Submarine, CVE-2023-46302)
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/remote-code-execution-risk-due-to-publicly-google-compute-engine-vm-instance-f1632dcb

## Description

Publicly exposed GCP VM instances running vulnerable Apache Submarine (CVE-2023-46302) pose a significant remote code execution risk. An attacker could exploit this vulnerability to gain complete control of the system. Attackers can scan for publicly accessible VMs with the vulnerable Apache Submarine application. Successful exploitation grants 'write', 'read', and 'execute' permissions, leading to arbitrary code execution and potential data breaches. Compromised systems can be used as pivoting points for further attacks within the cloud environment. Mitigation involves immediately patching the vulnerable Apache Submarine application to the latest version. Ensure all VMs are properly configured with appropriate firewall rules to restrict public access, only allowing necessary ports. Regular security scanning and vulnerability management practices are crucial. To prevent future occurrences, implement a robust security posture. Regularly update software, enforce least privilege access, and utilize network segmentation to limit the impact of potential breaches. Implement robust intrusion detection systems and security information and event management (SIEM) solutions.

## Remediation

[INTERNET_EXPOSURE] Restrict access to GCP VM instance by modifying VPC Firewall rules Log in to the GCP console Navigate to the Compute Engine dashboard Identify the reported VM instance that you want to restrict public access Under 'Network interfaces' section, click on the resource mentioned under 'Network' In 'VPC network details' page, go to 'FIREWALLS' tab Click on the firewall rules that allow unrestricted access (0.0.0.0/0) Select 'EDIT' under 'Source IPv4 ranges' remove (0.0.0.0/0) and add to the trusted IP address Click 'Save rules' to apply the changes [VULNERABILITY] Identify and access the reported resource affected by CVE-2023-46302 Perform thorough backups of software configurations and data before applying updates Refer below given URL to obtain more details on the vulnerability and fix https://nvd.nist.gov/vuln/detail/CVE-2023-46302
