# Secrets exposure risk due to publicly exposed and vulnerable GCP VM instance containing secrets and having risky IAM write permissions
Sev: Critical
Type: Detection
Cat: POSTURE
Module: CSPM
Assets: GOOGLE_COMPUTE_ENGINE_VM_INSTANCE
Clouds: GCP
FID: 60001429
FType: Secrets exposure risk due to publicly exposed and vulnerable GCP VM instance containing secrets and having risky IAM write permissions
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/secrets-exposure-risk-due-to-publicly-exposed-and-vulnerable-gcp-vm-instance-containing-secrets

## Description

Publicly exposed and vulnerable GCP VMs with excessive IAM permissions and stored secrets pose a significant security risk. Malicious actors could exploit vulnerabilities to gain unauthorized access. Attackers might exploit known vulnerabilities in the exposed VM to gain initial access. The presence of secrets and excessive IAM permissions, such as 'iam.serviceAccounts.create' or 'compute.instances.setIamPolicy', would enable privilege escalation, potentially leading to widespread compromise of the cloud environment. Mitigation involves immediately patching all identified vulnerabilities. Restricting network access to the VM and removing unnecessary IAM permissions, such as 'iam.serviceAccounts.create', 'compute.instances.setIamPolicy', to the principle of least privilege is crucial. All secrets should be removed or rotated. To prevent future occurrences, implement strong access control policies, regularly scan for vulnerabilities, and enforce a strict "secrets management" policy. Immediately revoke excessive permissions and remove any exposed secrets; enforce regular security audits.

## Remediation

[INTERNET_EXPOSURE] Restrict access to the GCP VM instance by modifying VPC Firewall rules Log in to the GCP console Navigate to the Compute Engine dashboard Identify the reported VM instance that you want to restrict public access Under the 'Network interfaces' section, click on the resource mentioned under 'Network' In the 'VPC network details' page, go to the 'FIREWALLS' tab Click on the firewall rules that allow unrestricted access (0.0.0.0/0) Select 'EDIT' under 'Source IPv4 ranges', remove (0.0.0.0/0), and add to the trusted IP address Click 'Save rules' to apply the changes [SECRETS_EXPOSURE] Including sensitive secrets in a host filesystem poses significant security risks. It can lead to privilege escalation, unauthorised access, and application disruptions. Maintain a secure environment by removing secrets from hosts. [PERMISSION] Remediation steps: Log in to the GCP console Navigate to the Compute Engine instance Find the service account used by the Compute Engine instance Navigate to the IAM service Find the binding between the service account used by the Compute Engine instance and the role with risky permissions Remove the binding Create a new binding with predefined or custom role without risky permissions, if necessary. [VULNERABILITY] Investigate, assess, prioritise, and patch high or critical vulnerabilities Investigate the affected software or package. Understand what the vulnerability is, what it affects, and how it can potentially be exploited. Determine the exploitability of the vulnerability based on your system's configurations and environment. For instance, if the vulnerable software is not currently running or if the package is not in use, it may not be exploitable. Prioritise the vulnerabilities that can be exploited remotely, as they pose a higher risk. Once prioritised, apply patches or updates to fix the vulnerabilities. If patches are not immediately available, consider implementing temporary workarounds or mitigations to reduce the risk until a patch is released.
