# Remote code execution risk due to publicly exposed and vulnerable GCP VM instance (Atlassian Confluence Server/Data Center, CVE-2022-26134)
Sev: Critical
Type: Detection
Cat: POSTURE
Module: CSPM
Assets: GOOGLE_COMPUTE_ENGINE_VM_INSTANCE
Clouds: GCP
FID: 60001317
FType: Remote code execution risk due to publicly exposed and vulnerable GCP VM instance (Atlassian Confluence Server/Data Center, CVE-2022-26134)
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/remote-code-execution-risk-due-to-publicly-exposed-and-vulnerable-gcp-vm-instance-atlassian

## Description

Publicly exposed GCP VM instances running vulnerable Atlassian Confluence Server/Data Center (CVE-2022-26134) pose a significant remote code execution risk. Attackers can exploit this vulnerability to gain unauthorized access and control. Attackers may scan for publicly accessible VMs with this known vulnerability. Successful exploitation allows arbitrary code execution, potentially leading to data breaches, privilege escalation, and further lateral movement within the organization's infrastructure. Compromise could result in substantial financial losses and reputational damage. Mitigate this risk by immediately patching the Atlassian Confluence Server/Data Center instances to address CVE-2022-26134. Restrict network access to these VMs, ensuring only authorized internal networks can connect. Regular vulnerability scanning and patching are essential security best practices. To prevent future occurrences, enforce principle of least privilege. Implement robust network segmentation and regularly review and update firewall rules. Prioritize patching and restrict public access to all critical servers.

## Remediation

[INTERNET_EXPOSURE] Restrict access to GCP VM instance by modifying VPC Firewall rules Log in to the GCP console Navigate to the Compute Engine dashboard Identify the reported VM instance that you want to restrict public access Under 'Network interfaces' section, click on the resource mentioned under 'Network' In 'VPC network details' page, go to 'FIREWALLS' tab Click on the firewall rules that allow unrestricted access (0.0.0.0/0) Select 'EDIT' under 'Source IPv4 ranges' remove (0.0.0.0/0) and add to the trusted IP address Click 'Save rules' to apply the changes [VULNERABILITY] Identify and access the reported resource affected by CVE-2022-26134 Perform thorough backups of software configurations and data before applying updates Refer below given URL to obtain more details on the vulnerability and fix https://nvd.nist.gov/vuln/detail/CVE-2022-26134
