# Remote code execution risk due to publicly exposed and vulnerable GCP VM instance (ReportLab, CVE-2023-33733)
Sev: High
Type: Detection
Cat: POSTURE
Module: CSPM
Assets: GOOGLE_COMPUTE_ENGINE_VM_INSTANCE
Clouds: GCP
FID: 60001329
FType: Remote code execution risk due to publicly exposed and vulnerable GCP VM instance (ReportLab, CVE-2023-33733)
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/remote-code-execution-risk-due-to-publicly-exposed-and-vulnerable-gcp-vm-instance-reportlab

## Description

Publicly exposed GCP VM instances with the ReportLab vulnerability (CVE-2023-33733) pose a significant remote code execution risk. Attackers can exploit this vulnerability to gain unauthorized access and control of the affected system. Exploitation could occur through network scanning identifying the publicly accessible VM and leveraging the known vulnerability in ReportLab. Successful exploitation grants attackers complete control, enabling data breaches, privilege escalation, and lateral movement within the cloud environment, resulting in potential financial loss and reputational damage. Mitigation involves immediately patching the vulnerable ReportLab software on the affected VM instance. Restricting network access to only necessary IP addresses via firewall rules further reduces the attack surface. Regular vulnerability scanning and patching practices are essential for proactive risk management. To prevent future occurrences, implement robust network segmentation, regularly scan for vulnerabilities, and promptly patch identified weaknesses. Enforce the principle of least privilege for all accounts and actively monitor network traffic for suspicious activity.

## Remediation

[INTERNET_EXPOSURE] Restrict access to GCP VM instance by modifying VPC Firewall rules Log in to the GCP console Navigate to the Compute Engine dashboard Identify the reported VM instance that you want to restrict public access Under 'Network interfaces' section, click on the resource mentioned under 'Network' In 'VPC network details' page, go to 'FIREWALLS' tab Click on the firewall rules that allow unrestricted access (0.0.0.0/0) Select 'EDIT' under 'Source IPv4 ranges' remove (0.0.0.0/0) and add to the trusted IP address Click 'Save rules' to apply the changes [VULNERABILITY] Identify and access the reported resource affected by CVE-2023-33733 Perform thorough backups of software configurations and data before applying updates Refer below given URL to obtain more details on the vulnerability and fix https://nvd.nist.gov/vuln/detail/CVE-2023-33733
