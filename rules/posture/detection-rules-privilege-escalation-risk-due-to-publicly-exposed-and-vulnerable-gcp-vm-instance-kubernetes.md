# Privilege escalation risk due to publicly exposed and vulnerable GCP VM instance [Kubernetes, CVE-2022-2385]
Sev: High
Type: Detection
Cat: POSTURE
Module: CSPM
Assets: GOOGLE_COMPUTE_ENGINE_VM_INSTANCE
Clouds: GCP
FID: 60001085
FType: Privilege escalation risk due to publicly exposed and vulnerable GCP VM instance [Kubernetes, CVE-2022-2385]
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/privilege-escalation-risk-due-to-publicly-exposed-and-vulnerable-gcp-vm-instance-kubernetes

## Description

Publicly exposed Google Cloud Platform (GCP) Virtual Machines (VMs) running Kubernetes with the CVE-2022-2385 vulnerability pose a significant privilege escalation risk. Attackers could exploit this attack path to gain unauthorized access and control of the affected VMs. Attackers can leverage the public exposure of these VMs to exploit the CVE-2022-2385 vulnerability. Successful exploitation allows attackers to elevate their privileges, potentially leading to data breaches, system compromise, and service disruptions. This risk is amplified by the Kubernetes environment, which often manages sensitive applications and data. Mitigation involves immediately patching the CVE-2022-2385 vulnerability on all affected GCP Virtual Machines. Restricting network access to these VMs to only authorized internal networks is crucial. Regular security scanning and vulnerability management practices should be implemented to proactively identify and address such exposures. To prevent future occurrences, implement robust network segmentation and regularly update the Kubernetes environment and its components. Employ a security information and event management (SIEM) system to monitor for suspicious activity and promptly remediate vulnerabilities to reduce the attack surface.

## Remediation

[INTERNET_EXPOSURE] Restrict access to GCP VM instance by modifying VPC Firewall rules Log in to the GCP console Navigate to the Compute Engine dashboard Identify the reported VM instance that you want to restrict public access Under 'Network interfaces' section, click on the resource mentioned under 'Network' In 'VPC network details' page, go to 'FIREWALLS' tab Click on the firewall rules that allow unrestricted access (0.0.0.0/0) Select 'EDIT' under 'Source IPv4 ranges' remove (0.0.0.0/0) and add to the trusted IP address Click 'Save rules' to apply the changes [VULNERABILITY] Identify and access the reported resource affected by CVE-2022-2385 Perform thorough backups of software configurations and data before applying updates Refer below given URL to obtain more details on the vulnerability and fix https://nvd.nist.gov/vuln/detail/CVE-2022-2385
