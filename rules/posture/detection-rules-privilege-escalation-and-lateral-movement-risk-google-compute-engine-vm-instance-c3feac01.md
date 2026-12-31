# Privilege escalation and lateral movement risk due to a publicly exposed and vulnerable GCP VM instance with primitive basic role assigned
Sev: Critical
Type: Detection
Cat: POSTURE
Module: CSPM
Assets: GOOGLE_COMPUTE_ENGINE_VM_INSTANCE
Clouds: GCP
FID: 60001111
FType: Privilege escalation and lateral movement risk due to a publicly exposed and vulnerable GCP VM instance with primitive basic role assigned
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/privilege-escalation-and-lateral-movement-risk-google-compute-engine-vm-instance-c3feac01

## Description

Publicly exposed GCP VMs with 'roles/editor' or 'roles/owner' present a significant security risk, enabling attackers to gain unauthorized access and escalate privileges. Attackers can exploit publicly accessible vulnerabilities on these VMs to gain initial access. Basic roles like 'roles/editor' and 'roles/owner' grant extensive permissions, facilitating privilege escalation and lateral movement within the GCP environment. This compromises data confidentiality, integrity, and availability. Mitigation involves immediately restricting public access to vulnerable VMs. Implement least privilege access by replacing broad roles like 'roles/editor' and 'roles/owner' with more granular, least-privilege roles tailored to specific tasks. Prioritize patching all critical and high vulnerabilities. To prevent future occurrences, regularly scan for publicly exposed VMs and vulnerabilities. Enforce least privilege access consistently. Implement strong access controls and regularly review and update role assignments. Prioritize patching and configuration management.

## Remediation

[INTERNET_EXPOSURE] Restrict access to GCP VM instance by modifying VPC Firewall rules Log in to the GCP console Navigate to the Compute Engine dashboard Identify the reported VM instance that you want to restrict public access Under 'Network interfaces' section, click on the resource mentioned under 'Network' In 'VPC network details' page, go to 'FIREWALLS' tab Click on the firewall rules that allow unrestricted access (0.0.0.0/0) Select 'EDIT' under 'Source IPv4 ranges' remove (0.0.0.0/0) and add to the trusted IP address Click 'Save rules' to apply the changes [MISCONFIGURATION] It is recommended to the principle of least privilege for granting access. To create a new instance with desired service account, please refer to the URL given below: https://cloud.google.com/compute/docs/access/create-enable-service-accounts-for-instances#using To update the assigned service account to VM, please refer to the URL given below: https://cloud.google.com/compute/docs/access/create-enable-service-accounts-for-instances#changeserviceaccountandscopes To update priviledges granted to a service account, please refer to the URL given below: https://cloud.google.com/iam/docs/granting-changing-revoking-access [VULNERABILITY] Investigate, assess, prioritize, and patch high or critical vulnerabilities 1: Investigate the affected software or package. Understand what the vulnerability is, what it affects, and how it can potentially be exploited. 2: Determine the exploitability of the vulnerability based on your system's configurations and environment. For instance, if the vulnerable software is not currently running or if the package is not in use, it may not be exploitable. 3: Prioritize the vulnerabilities that can be exploited remotely as they pose a higher risk. Once prioritized, apply patches or updates to fix the vulnerabilities. If patches are not immediately available, consider implementing temporary workarounds or mitigations to reduce the risk until a patch is released.
