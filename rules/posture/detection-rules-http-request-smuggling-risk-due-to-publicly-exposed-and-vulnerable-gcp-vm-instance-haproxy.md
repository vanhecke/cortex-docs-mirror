# HTTP request smuggling risk due to publicly exposed and vulnerable GCP VM instance [HAProxy, CVE-2023-25725]
Sev: High
Type: Detection
Cat: POSTURE
Module: CSPM
Assets: GOOGLE_COMPUTE_ENGINE_VM_INSTANCE
Clouds: GCP
FID: 60001088
FType: HTTP request smuggling risk due to publicly exposed and vulnerable GCP VM instance [HAProxy, CVE-2023-25725]
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/http-request-smuggling-risk-due-to-publicly-exposed-and-vulnerable-gcp-vm-instance-haproxy

## Description

Publicly exposed GCP VM instances running vulnerable HAProxy (CVE-2023-25725) pose a significant HTTP request smuggling risk. Attackers can exploit this vulnerability to manipulate HTTP requests, potentially bypassing security controls and gaining unauthorized access. Attackers might craft malicious HTTP requests that are misinterpreted by the vulnerable HAProxy, leading to the injection of arbitrary commands or data. This could result in unauthorized access to sensitive information, data modification, or even complete server compromise. The public exposure of the VM significantly increases the attack surface and likelihood of successful exploitation. Mitigation involves updating HAProxy to a patched version that addresses CVE-2023-25725. This is critical to prevent request smuggling attacks. Additionally, ensure the VM is not publicly accessible unless absolutely necessary; configure appropriate firewall rules to restrict inbound traffic. Immediately patch HAProxy to the latest version. Restrict public access to the VM instance by configuring firewalls and network security groups. Regularly scan for vulnerabilities and maintain up-to-date software.

## Remediation

[INTERNET_EXPOSURE] Restrict access to GCP VM instance by modifying VPC Firewall rules Log in to the GCP console Navigate to the Compute Engine dashboard Identify the reported VM instance that you want to restrict public access Under 'Network interfaces' section, click on the resource mentioned under 'Network' In 'VPC network details' page, go to 'FIREWALLS' tab Click on the firewall rules that allow unrestricted access (0.0.0.0/0) Select 'EDIT' under 'Source IPv4 ranges' remove (0.0.0.0/0) and add to the trusted IP address Click 'Save rules' to apply the changes [VULNERABILITY] Identify and access the reported resource affected by CVE-2023-25725 Perform thorough backups of software configurations and data before applying updates Refer below given URL to obtain more details on the vulnerability and fix https://nvd.nist.gov/vuln/detail/CVE-2023-25725
