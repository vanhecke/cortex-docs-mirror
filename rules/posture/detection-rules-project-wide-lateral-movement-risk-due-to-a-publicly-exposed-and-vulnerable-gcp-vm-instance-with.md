# Project-Wide Lateral Movement risk due to a publicly exposed and vulnerable GCP VM instance with update instance metadata permission
Sev: High
Type: Detection
Cat: POSTURE
Module: CSPM
Assets: GOOGLE_COMPUTE_ENGINE_VM_INSTANCE
Clouds: GCP
FID: 60001415
FType: Project-Wide Lateral Movement risk due to a publicly exposed and vulnerable GCP VM instance with update instance metadata permission
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/project-wide-lateral-movement-risk-due-to-a-publicly-exposed-and-vulnerable-gcp-vm-instance-with

## Description

Publicly exposed and vulnerable GCP VMs with 'compute.projects.setCommonInstanceMetadata' permission pose a significant lateral movement risk. Attackers could exploit this attack path by leveraging the public exposure to gain initial access. Successful exploitation allows them to modify instance metadata across the project, potentially deploying malicious scripts and achieving widespread compromise. This enables further lateral movement within the GCP environment. Mitigate this risk by immediately revoking the 'compute.projects.setCommonInstanceMetadata' permission from the affected VM. Restricting this permission to only necessary accounts minimizes the potential blast radius of a compromise. Furthermore, ensure all VMs are patched against known vulnerabilities and not publicly accessible unless explicitly required. To prevent future occurrences, implement a least privilege access model. Regularly review and audit permissions assigned to all VMs. Restrict public access and implement robust network security controls. Prioritize patching and vulnerability management.

## Remediation

[INTERNET_EXPOSURE] Restrict access to the GCP VM instance by modifying VPC Firewall rules Log in to the GCP console Navigate to the Compute Engine dashboard Identify the reported VM instance that you want to restrict public access Under the 'Network interfaces' section, click on the resource mentioned under 'Network' In the 'VPC network details' page, go to the 'FIREWALLS' tab Click on the firewall rules that allow unrestricted access (0.0.0.0/0) Select 'EDIT' under 'Source IPv4 ranges', remove (0.0.0.0/0), and add a trusted IP address Click 'Save' to apply the changes [PERMISSION] Remediation steps: Log in to the GCP console Navigate to the Compute Engine instance and note the Service account name under the 'API and identity management' section Navigate to the IAM service Find the binding between the service account used by the Compute Engine instance and the Admin role Remove the binding Create a new binding with a predefined or custom role without risky permissions, if necessary. Repeat if there is a binding of the service account with another Admin role [VULNERABILITY] Investigate, assess, prioritise, and patch high or critical vulnerabilities 1: Investigate the affected software or package. Understand what the vulnerability is, what it affects, and how it can potentially be exploited. 2: Determine the exploitability of the vulnerability based on your system's configurations and environment. For instance, if the vulnerable software is not currently running or if the package is not in use, it may not be exploitable. 3: Prioritise the vulnerabilities that can be exploited remotely, as they pose a higher risk. Once prioritised, apply patches or updates to fix the vulnerabilities. If patches are not immediately available, consider implementing temporary workarounds or mitigations to reduce the risk until a patch is released.
