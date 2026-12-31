# Data destruction risk due to a publicly exposed and vulnerable GCP VM instance with delete permissions
Sev: Critical
Type: Detection
Cat: POSTURE
Module: CSPM
Assets: GOOGLE_COMPUTE_ENGINE_VM_INSTANCE
Clouds: GCP
FID: 60001037
FType: Data destruction risk due to a publicly exposed and vulnerable GCP VM instance with delete permissions
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/data-destruction-risk-due-to-a-publicly-exposed-and-vulnerable-gcp-vm-instance-with-delete

## Description

Publicly exposed GCP Virtual Machines with high or critical vulnerabilities and 'compute.instances.delete', 'compute.disks.delete', 'compute.snapshots.delete', 'compute.images.delete', 'storage.buckets.delete', 'cloudsql.databases.delete', 'cloudsql.instances.delete', and 'file.instances.delete' permissions pose a significant data destruction risk. Attackers could exploit this attack path to delete critical data. Compromised VMs with these permissions can be leveraged to delete cloud storage buckets, snapshots, images, and databases, resulting in irreversible data loss and potential service disruption. The attacker could exploit publicly accessible vulnerabilities to gain unauthorized access and execute the delete commands. This exposes sensitive information and critical business assets. Mitigate this risk by immediately revoking unnecessary 'compute.instances.delete', 'compute.disks.delete', 'compute.snapshots.delete', 'compute.images.delete', 'storage.buckets.delete', 'cloudsql.databases.delete', 'cloudsql.instances.delete', and 'file.instances.delete' permissions from vulnerable instances. Implement strong access controls and regularly patch vulnerabilities to minimize attack surface. Least privilege access should be enforced consistently. Restrict public access to Virtual Machines. Patch all critical and high vulnerabilities. Implement network segmentation and robust intrusion detection systems. Regularly review and audit assigned permissions, ensuring only essential privileges are granted.

## Remediation

[INTERNET_EXPOSURE] Restrict access to GCP VM instance by modifying VPC Firewall rules Log in to the GCP console Navigate to the Compute Engine dashboard Identify the reported VM instance that you want to restrict public access Under 'Network interfaces' section, click on the resource mentioned under 'Network' In 'VPC network details' page, go to 'FIREWALLS' tab Click on the firewall rules that allow unrestricted access (0.0.0.0/0) Select 'EDIT' under 'Source IPv4 ranges' remove (0.0.0.0/0) and add to the trusted IP address Click 'Save rules' to apply the changes [PERMISSION] Remediation steps: Log in to the GCP console 2. Navigate to the Compute Engine instance 3. Navigate to the IAM service 4. Find the binding between the service account used by the Compute Engine instance and the Admin role 5. Remove the binding 6. Create a new binding with predefined or custom role without risky permissions, if necessary. Repeat if there is a binding of the service account with another Admin role [VULNERABILITY] Investigate, assess, prioritize, and patch high or critical vulnerabilities 1: Investigate the affected software or package. Understand what the vulnerability is, what it affects, and how it can potentially be exploited. 2: Determine the exploitability of the vulnerability based on your system's configurations and environment. For instance, if the vulnerable software is not currently running or if the package is not in use, it may not be exploitable. 3: Prioritize the vulnerabilities that can be exploited remotely as they pose a higher risk. Once prioritized, apply patches or updates to fix the vulnerabilities. If patches are not immediately available, consider implementing temporary workarounds or mitigations to reduce the risk until a patch is released.
