# Remote code execution risk due to publicly exposed and vulnerable GCP VM instance (Apache ActiveMQ, CVE-2023-46604)
Sev: High
Type: Detection
Cat: POSTURE
Module: CSPM
Assets: GOOGLE_COMPUTE_ENGINE_VM_INSTANCE
Clouds: GCP
FID: 60001326
FType: Remote code execution risk due to publicly exposed and vulnerable GCP VM instance (Apache ActiveMQ, CVE-2023-46604)
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/remote-code-execution-risk-due-to-publicly-google-compute-engine-vm-instance-103620c8

## Description

Publicly accessible GCP VM instances running vulnerable Apache ActiveMQ (CVE-2023-46604) pose a significant remote code execution risk. Attackers can exploit this vulnerability to gain unauthorized access and control of the system. Exploitation involves attackers scanning for publicly exposed instances with the known vulnerability. Successful exploitation grants attackers 'administrator' privileges, enabling arbitrary code execution, data exfiltration, and lateral movement within the cloud environment. This compromises confidentiality, integrity, and availability, potentially leading to significant financial and reputational damage. Mitigation involves immediately patching the vulnerable Apache ActiveMQ instances with the latest security updates. Restricting network access to only authorized IP addresses or ranges via firewall rules further reduces the attack surface. Regular vulnerability scanning and penetration testing are crucial preventative measures. To prevent future occurrences, enforce least privilege access, regularly update software, and implement robust network security controls. Immediately patch the vulnerable instances and implement appropriate network access restrictions to contain the risk.

## Remediation

[INTERNET_EXPOSURE] Restrict access to GCP VM instance by modifying VPC Firewall rules Log in to the GCP console Navigate to the Compute Engine dashboard Identify the reported VM instance that you want to restrict public access Under 'Network interfaces' section, click on the resource mentioned under 'Network' In 'VPC network details' page, go to 'FIREWALLS' tab Click on the firewall rules that allow unrestricted access (0.0.0.0/0) Select 'EDIT' under 'Source IPv4 ranges' remove (0.0.0.0/0) and add to the trusted IP address Click 'Save rules' to apply the changes [VULNERABILITY] Identify and access the reported resource affected by CVE-2023-46604 Perform thorough backups of software configurations and data before applying updates Refer below given URL to obtain more details on the vulnerability and fix https://nvd.nist.gov/vuln/detail/CVE-2023-46604
