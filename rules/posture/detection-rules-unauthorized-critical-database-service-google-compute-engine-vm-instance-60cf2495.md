# Unauthorized critical database service modifications risk due to a publicly exposed and vulnerable GCP VM instance with database management 'write' permissions
Sev: Critical
Type: Detection
Cat: POSTURE
Module: CSPM
Assets: GOOGLE_COMPUTE_ENGINE_VM_INSTANCE
Clouds: GCP
FID: 60001058
FType: Unauthorized critical database service modifications risk due to a publicly exposed and vulnerable GCP VM instance with database management 'write' permissions
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/unauthorized-critical-database-service-google-compute-engine-vm-instance-60cf2495

## Description

Publicly exposed, vulnerable GCP VMs with 'write' permissions to critical database services pose a significant security risk. Malicious actors could exploit vulnerabilities to gain unauthorized access and modify databases. Attackers could exploit this attack path by leveraging publicly exposed vulnerabilities on a GCP Virtual Machine to gain unauthorized access. The presence of 'write' permissions, such as 'cloudsql.databases.update' or 'spanner.databases.write', allows attackers to modify critical database services, leading to data breaches or service disruptions. Mitigate this risk by immediately patching identified vulnerabilities on the affected GCP Virtual Machine. Restrict network access to the Virtual Machine, allowing only necessary inbound traffic. Implement the principle of least privilege, granting only the minimum necessary database permissions. To prevent future occurrences, regularly scan for vulnerabilities and misconfigurations. Employ a robust access control strategy, regularly reviewing and minimizing database permissions assigned to all Virtual Machines. Enforce strong network segmentation to isolate sensitive database services.

## Remediation

[INTERNET_EXPOSURE] Restrict access to GCP VM instance by modifying VPC Firewall rules Log in to the GCP console Navigate to the Compute Engine dashboard Identify the reported VM instance that you want to restrict public access Under 'Network interfaces' section, click on the resource mentioned under 'Network' In 'VPC network details' page, go to 'FIREWALLS' tab Click on the firewall rules that allow unrestricted access (0.0.0.0/0) Select 'EDIT' under 'Source IPv4 ranges' remove (0.0.0.0/0) and add to the trusted IP address Click 'Save rules' to apply the changes [PERMISSION] Remediation steps: Log in to the GCP console Navigate to the Compute Engine instance Navigate to the IAM service Find the binding between the service account used by the Compute Engine instance and the Admin role Remove the binding Create a new binding with predefined or custom role without risky permissions, if necessary. Repeat if there is a binding of the service account with another Admin role' [VULNERABILITY] Investigate, assess, prioritize, and patch high or critical vulnerabilities 1: Investigate the affected software or package. Understand what the vulnerability is, what it affects, and how it can potentially be exploited. 2: Determine the exploitability of the vulnerability based on your system's configurations and environment. For instance, if the vulnerable software is not currently running or if the package is not in use, it may not be exploitable. 3: Prioritize the vulnerabilities that can be exploited remotely as they pose a higher risk. Once prioritized, apply patches or updates to fix the vulnerabilities. If patches are not immediately available, consider implementing temporary workarounds or mitigations to reduce the risk until a patch is released.
