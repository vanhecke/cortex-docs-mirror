# Remote Code Execution (RCE) risk due to publicly exposed and vulnerable GCP VM instance [Node.js, CVE-2021-21315]
Sev: High
Type: Detection
Cat: POSTURE
Module: CSPM
Assets: GOOGLE_COMPUTE_ENGINE_VM_INSTANCE
Clouds: GCP
FID: 60001196
FType: Remote Code Execution (RCE) risk due to publicly exposed and vulnerable GCP VM instance [Node.js, CVE-2021-21315]
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/remote-code-execution-rce-risk-due-to-publicly-exposed-and-vulnerable-gcp-vm-instance

## Description

Publicly accessible GCP VM instances running vulnerable Node.js applications (CVE-2021-21315) pose a significant Remote Code Execution (RCE) risk. Attackers can exploit this vulnerability to gain unauthorized access and control of the affected system. Compromise occurs when attackers leverage the known vulnerability in the exposed Node.js application to inject and execute malicious commands. This grants them complete control, potentially leading to data breaches, system disruption, and lateral movement within the cloud environment. Successful exploitation allows for complete compromise of the affected machine. Mitigation involves immediately patching the Node.js application to address CVE-2021-21315. Restricting network access to the VM instance by configuring appropriate firewall rules is crucial to prevent unauthorized access. Regular security scanning and vulnerability management practices are also essential. To prevent future occurrences, enforce least privileged permissions, regularly update software, implement robust input validation, and utilize web application firewalls. Prioritize patching known vulnerabilities and maintain strong network security configurations.

## Remediation

[INTERNET_EXPOSURE] Restrict access to GCP VM instance by modifying VPC Firewall rules Log in to the GCP console Navigate to the Compute Engine dashboard Identify the reported VM instance that you want to restrict public access Under 'Network interfaces' section, click on the resource mentioned under 'Network' In 'VPC network details' page, go to 'FIREWALLS' tab Click on the firewall rules that allow unrestricted access (0.0.0.0/0) Select 'EDIT' under 'Source IPv4 ranges' remove (0.0.0.0/0) and add to the trusted IP address Click 'Save rules' to apply the changes [VULNERABILITY] Identify and access the reported resource affected by CVE-2021-21315 Perform thorough backups of software configurations and data before applying updates Refer below given URL to obtain more details on the vulnerability and fix https://nvd.nist.gov/vuln/detail/CVE-2021-21315
