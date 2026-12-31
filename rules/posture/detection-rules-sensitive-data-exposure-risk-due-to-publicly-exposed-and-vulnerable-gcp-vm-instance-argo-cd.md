# Sensitive data exposure risk due to publicly exposed and vulnerable GCP VM instance (Argo CD, CVE-2022-24348)
Sev: High
Type: Detection
Cat: POSTURE
Module: CSPM
Assets: GOOGLE_COMPUTE_ENGINE_VM_INSTANCE
Clouds: GCP
FID: 60001311
FType: Sensitive data exposure risk due to publicly exposed and vulnerable GCP VM instance (Argo CD, CVE-2022-24348)
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/sensitive-data-exposure-risk-due-to-publicly-exposed-and-vulnerable-gcp-vm-instance-argo-cd

## Description

Publicly exposed GCP Virtual Machines with the Argo CD vulnerability (CVE-2022-24348) risk sensitive data exposure. Attackers could exploit this vulnerability to access sensitive information. Attackers can exploit this attack path by leveraging the publicly accessible nature of the GCP Virtual Machine and the known vulnerability (CVE-2022-24348) in Argo CD. This allows unauthorized access to sensitive data like credentials and API keys, potentially leading to data breaches and system compromise. Mitigation involves immediately patching the Argo CD vulnerability (CVE-2022-24348) on the affected GCP Virtual Machine. Restricting network access to the instance through firewalls or virtual private clouds is crucial to prevent public exposure. Regular vulnerability scanning and penetration testing are also recommended. To prevent future occurrences, enforce least privilege principles and regularly update software. Implement robust network segmentation and access controls. Immediately patch the identified vulnerability and restrict public access to the GCP Virtual Machine.

## Remediation

[INTERNET_EXPOSURE] Restrict access to GCP VM instance by modifying VPC Firewall rules Log in to the GCP console Navigate to the Compute Engine dashboard Identify the reported VM instance that you want to restrict public access Under 'Network interfaces' section, click on the resource mentioned under 'Network' In 'VPC network details' page, go to 'FIREWALLS' tab Click on the firewall rules that allow unrestricted access (0.0.0.0/0) Select 'EDIT' under 'Source IPv4 ranges' remove (0.0.0.0/0) and add to the trusted IP address Click 'Save rules' to apply the changes [VULNERABILITY] Identify and access the reported resource affected by CVE-2022-24348 Perform thorough backups of software configurations and data before applying updates Refer below given URL to obtain more details on the vulnerability and fix https://nvd.nist.gov/vuln/detail/CVE-2022-24348
