# Cloud Log tampering risk due to a publicly exposed and vulnerable GCP VM instance with permissions to disrupt logging
Sev: Critical
Type: Detection
Cat: POSTURE
Module: CSPM
Assets: GOOGLE_COMPUTE_ENGINE_VM_INSTANCE
Clouds: GCP
FID: 60001109
FType: Cloud Log tampering risk due to a publicly exposed and vulnerable GCP VM instance with permissions to disrupt logging
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/cloud-log-tampering-risk-due-to-a-publicly-exposed-and-vulnerable-gcp-vm-instance-with

## Description

Compromised publicly exposed GCP VMs with 'logging.logMetrics.delete', 'logging.logMetrics.update', 'logging.buckets.delete', 'logging.buckets.update', 'logging.logs.delete', 'logging.sinks.delete', and 'logging.sinks.update' permissions pose a significant security risk. Malicious actors could exploit vulnerabilities to gain unauthorized access. Attackers might exploit known vulnerabilities on a publicly accessible VM. Successful exploitation grants access, potentially allowing modification or deletion of log data via the assigned permissions. This compromises audit trails and hinders investigation capabilities. Data loss and inability to trace malicious activities are major consequences. Mitigation involves restricting public access to the VM instance. Immediately revoke or restrict the excessive logging permissions granted to the VM. Implement least privilege access control, granting only necessary permissions. Regular vulnerability scanning and patching are crucial to prevent exploitation. To prevent future occurrences, enforce least privilege, regularly review and adjust permissions assigned to VMs. Implement strong network security controls, such as firewalls, to prevent unauthorized access. Prioritize patching known vulnerabilities promptly.

## Remediation

[INTERNET_EXPOSURE] Restrict access to GCP VM instance by modifying VPC Firewall rules Log in to the GCP console Navigate to the Compute Engine dashboard Identify the reported VM instance that you want to restrict public access Under 'Network interfaces' section, click on the resource mentioned under 'Network' In 'VPC network details' page, go to 'FIREWALLS' tab Click on the firewall rules that allow unrestricted access (0.0.0.0/0) Select 'EDIT' under 'Source IPv4 ranges' remove (0.0.0.0/0) and add to the trusted IP address Click 'Save rules' to apply the changes [PERMISSION] Remediation steps: Log in to the GCP console Navigate to the Compute Engine instance Navigate to the IAM service Find the binding between the service account used by the Compute Engine instance and the Admin role Remove the binding Create a new binding with predefined or custom role without risky permissions, if necessary. Repeat if there is a binding of the service account with another Admin role [VULNERABILITY] Investigate, assess, prioritize, and patch high or critical vulnerabilities 1: Investigate the affected software or package. Understand what the vulnerability is, what it affects, and how it can potentially be exploited. 2: Determine the exploitability of the vulnerability based on your system's configurations and environment. For instance, if the vulnerable software is not currently running or if the package is not in use, it may not be exploitable. 3: Prioritize the vulnerabilities that can be exploited remotely as they pose a higher risk. Once prioritized, apply patches or updates to fix the vulnerabilities. If patches are not immediately available, consider implementing temporary workarounds or mitigations to reduce the risk until a patch is released.
