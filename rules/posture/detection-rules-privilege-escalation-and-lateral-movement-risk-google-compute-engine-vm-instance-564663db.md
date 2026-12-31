# Privilege escalation and lateral movement risk due to a publicly exposed and vulnerable GCP VM instance with Compute Engine default service account assigned
Sev: Critical
Type: Detection
Cat: POSTURE
Module: CSPM
Assets: GOOGLE_COMPUTE_ENGINE_VM_INSTANCE
Clouds: GCP
FID: 60001067
FType: Privilege escalation and lateral movement risk due to a publicly exposed and vulnerable GCP VM instance with Compute Engine default service account assigned
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/privilege-escalation-and-lateral-movement-risk-google-compute-engine-vm-instance-564663db

## Description

Publicly exposed GCP Compute Engine VMs with the default service account assigned pose a significant privilege escalation and lateral movement risk. Malicious actors can exploit vulnerabilities to gain initial access. Attackers might leverage publicly accessible vulnerabilities to compromise a VM. The default service account, possessing broad permissions, facilitates privilege escalation and lateral movement within the GCP environment, enabling unauthorized access to sensitive resources. Mitigate this risk by restricting public access to VMs. Implement least privilege access controls, assigning only necessary permissions to the default service account or replacing it with a service account with limited permissions. Regularly patch and scan VMs for vulnerabilities. Immediately revoke unnecessary permissions from the default service account. Replace it with a service account having restricted roles. Apply security patches and restrict public network access to the vulnerable VMs.

## Remediation

[INTERNET_EXPOSURE] Restrict access to GCP VM instance by modifying VPC Firewall rules Log in to the GCP console Navigate to the Compute Engine dashboard Identify the reported VM instance that you want to restrict public access Under 'Network interfaces' section, click on the resource mentioned under 'Network' In 'VPC network details' page, go to 'FIREWALLS' tab Click on the firewall rules that allow unrestricted access (0.0.0.0/0) Select 'EDIT' under 'Source IPv4 ranges' remove (0.0.0.0/0) and add to the trusted IP address Click 'Save rules' to apply the changes [MISCONFIGURATION] Log in to GCP Console Navigate to 'Compute Engine' and click on 'VM instances' Search for the alerted instance and click on the instance name To make a change first we have to stop the instance; click on 'STOP' from the top menu Click on 'EDIT' and Go to section 'Service account' From the dropdown select a non-default service account Click on 'Save' Click on 'START/RESUME' from the top menu [VULNERABILITY] Investigate, assess, prioritize, and patch high or critical vulnerabilities 1: Investigate the affected software or package. Understand what the vulnerability is, what it affects, and how it can potentially be exploited. 2: Determine the exploitability of the vulnerability based on your system's configurations and environment. For instance, if the vulnerable software is not currently running or if the package is not in use, it may not be exploitable. 3: Prioritize the vulnerabilities that can be exploited remotely as they pose a higher risk. Once prioritized, apply patches or updates to fix the vulnerabilities. If patches are not immediately available, consider implementing temporary workarounds or mitigations to reduce the risk until a patch is released.
