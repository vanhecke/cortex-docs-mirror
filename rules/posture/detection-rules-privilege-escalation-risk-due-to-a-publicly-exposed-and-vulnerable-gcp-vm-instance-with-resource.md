# Privilege escalation risk due to a publicly exposed and vulnerable GCP VM instance with Resource Manager permissions
Sev: Critical
Type: Detection
Cat: POSTURE
Module: CSPM
Assets: GOOGLE_COMPUTE_ENGINE_VM_INSTANCE
Clouds: GCP
FID: 60001419
FType: Privilege escalation risk due to a publicly exposed and vulnerable GCP VM instance with Resource Manager permissions
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/privilege-escalation-risk-due-to-a-publicly-exposed-and-vulnerable-gcp-vm-instance-with-resource

## Description

Publicly exposed GCP VMs with 'resourcemanager.organizations.setIamPolicy', 'resourcemanager.folders.setIamPolicy', and 'resourcemanager.projects.setIamPolicy' permissions pose a significant privilege escalation risk. Attackers can exploit vulnerabilities on these exposed VMs to gain initial access. Compromised VMs with these permissions enable attackers to modify IAM policies across the organization, folders, and projects. This allows for complete control and unauthorized actions, leading to data breaches or service disruptions. Mitigate this risk by immediately restricting public access to all VMs. Apply least privilege principles; only grant necessary permissions to VMs. Regularly scan for vulnerabilities and remediate them promptly. Prioritize patching and vulnerability remediation. Regularly review and minimize the permissions assigned to all compute instances. Implement strong network security controls, including firewalls, to prevent unauthorized access.

## Remediation

[INTERNET_EXPOSURE] Restrict access to the GCP VM instance by modifying VPC Firewall rules Log in to the GCP console Navigate to the Compute Engine dashboard Identify the reported VM instance that you want to restrict public access Under the 'Network interfaces' section, click on the resource mentioned under 'Network' In the 'VPC network details' page, go to the 'FIREWALLS' tab Click on the firewall rules that allow unrestricted access (0.0.0.0/0) Select 'EDIT' under 'Source IPv4 ranges', remove (0.0.0.0/0), and add a trusted IP address Click 'Save' to apply the changes [PERMISSION] Remediation steps: Log in to the GCP console Navigate to the Compute Engine instance and note the Service account name under the 'API and identity management' section Navigate to the IAM service Find the binding between the service account used by the Compute Engine instance and the Admin role Remove the binding Create a new binding with a predefined or custom role without risky permissions, if necessary. Repeat if there is a binding of the service account with another Admin role [VULNERABILITY] Investigate, assess, prioritise, and patch high or critical vulnerabilities 1: Investigate the affected software or package. Understand what the vulnerability is, what it affects, and how it can potentially be exploited. 2: Determine the exploitability of the vulnerability based on your system's configurations and environment. For instance, if the vulnerable software is not currently running or if the package is not in use, it may not be exploitable. 3: Prioritise the vulnerabilities that can be exploited remotely, as they pose a higher risk. Once prioritised, apply patches or updates to fix the vulnerabilities. If patches are not immediately available, consider implementing temporary workarounds or mitigations to reduce the risk until a patch is released.
