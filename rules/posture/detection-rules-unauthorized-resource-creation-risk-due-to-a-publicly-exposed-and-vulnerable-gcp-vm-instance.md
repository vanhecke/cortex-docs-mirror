# Unauthorized Resource Creation risk due to a publicly exposed and vulnerable GCP VM instance with risky Deployment Manager permissions
Sev: High
Type: Detection
Cat: POSTURE
Module: CSPM
Assets: GOOGLE_COMPUTE_ENGINE_VM_INSTANCE
Clouds: GCP
FID: 60001110
FType: Unauthorized Resource Creation risk due to a publicly exposed and vulnerable GCP VM instance with risky Deployment Manager permissions
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/unauthorized-resource-creation-risk-due-to-a-publicly-exposed-and-vulnerable-gcp-vm-instance

## Description

Publicly exposed GCP VMs with 'deploymentmanager.deployments.create' and 'deploymentmanager.deployments.update' permissions pose a significant security risk. Malicious actors could exploit vulnerabilities to gain access and leverage these permissions to create unauthorized resources. Attackers might exploit known vulnerabilities in a publicly accessible VM. Successful exploitation grants access, enabling the creation of new GCP resources via the Deployment Manager API. This expands the attack surface, potentially leading to data breaches, resource exhaustion, or further compromise. Mitigate this risk by immediately revoking unnecessary 'deploymentmanager.deployments.create' and 'deploymentmanager.deployments.update' permissions from the vulnerable VM instance. Implement the principle of least privilege, granting only required permissions. Patch all identified vulnerabilities promptly. Restrict public access to the VM instance. Apply appropriate network security rules to limit inbound traffic and prevent unauthorized access. Regularly review and update permissions assigned to all compute instances.

## Remediation

[INTERNET_EXPOSURE] Restrict access to GCP VM instance by modifying VPC Firewall rules Log in to the GCP console Navigate to the Compute Engine dashboard Identify the reported VM instance that you want to restrict public access Under 'Network interfaces' section, click on the resource mentioned under 'Network' In 'VPC network details' page, go to 'FIREWALLS' tab Click on the firewall rules that allow unrestricted access (0.0.0.0/0) Select 'EDIT' under 'Source IPv4 ranges' remove (0.0.0.0/0) and add to the trusted IP address Click 'Save rules' to apply the changes [PERMISSION] Remediation steps: Log in to the GCP console Navigate to the Compute Engine instance Navigate to the IAM service Find the binding between the service account used by the Compute Engine instance and the Admin role Remove the binding Create a new binding with predefined or custom role without risky permissions, if necessary. Repeat if there is a binding of the service account with another Admin role [VULNERABILITY] Investigate, assess, prioritize, and patch high or critical vulnerabilities 1: Investigate the affected software or package. Understand what the vulnerability is, what it affects, and how it can potentially be exploited. 2: Determine the exploitability of the vulnerability based on your system's configurations and environment. For instance, if the vulnerable software is not currently running or if the package is not in use, it may not be exploitable. 3: Prioritize the vulnerabilities that can be exploited remotely as they pose a higher risk. Once prioritized, apply patches or updates to fix the vulnerabilities. If patches are not immediately available, consider implementing temporary workarounds or mitigations to reduce the risk until a patch is released.
