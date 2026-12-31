# Privilege escalation risk due to a publicly exposed and vulnerable GCP VM instance with IAM Role update permissions
Sev: Critical
Type: Detection
Cat: POSTURE
Module: CSPM
Assets: GOOGLE_COMPUTE_ENGINE_VM_INSTANCE
Clouds: GCP
FID: 60001420
FType: Privilege escalation risk due to a publicly exposed and vulnerable GCP VM instance with IAM Role update permissions
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/privilege-escalation-risk-due-to-a-publicly-exposed-and-vulnerable-gcp-vm-instance-with-iam-role

## Description

Publicly exposed, vulnerable Google Cloud Platform (GCP) virtual machines (VMs) with 'iam.roles.update' and 'iam.roles.get' permissions pose a significant privilege escalation risk. Attackers could exploit vulnerabilities to gain initial access, then leverage these permissions to elevate privileges and compromise the entire cloud environment. Exploitation could occur through various methods such as known vulnerabilities in the VM's operating system or applications. Successful exploitation grants unauthorized access, enabling attackers to modify IAM roles, potentially granting themselves complete control over resources and data. This results in data breaches, service disruption, and significant financial losses. Mitigation involves immediately restricting public access to vulnerable VMs. Implement robust patching and vulnerability management practices to address known weaknesses. Review and minimize IAM permissions granted to VMs, adhering to the principle of least privilege. Only grant necessary access for operational tasks. To break the attack chain, promptly patch identified vulnerabilities. Immediately revoke or restrict the 'iam.roles.update' and 'iam.roles.get' permissions from the affected VM. Implement network segmentation to limit the blast radius of any compromise.

## Remediation

[INTERNET_EXPOSURE] Restrict access to the GCP VM instance by modifying VPC Firewall rules Log in to the GCP console Navigate to the Compute Engine dashboard Identify the reported VM instance that you want to restrict public access Under the 'Network interfaces' section, click on the resource mentioned under 'Network' In the 'VPC network details' page, go to the 'FIREWALLS' tab Click on the firewall rules that allow unrestricted access (0.0.0.0/0) Select 'EDIT' under 'Source IPv4 ranges', remove (0.0.0.0/0), and add a trusted IP address Click 'Save' to apply the changes [PERMISSION] Remediation steps: Log in to the GCP console Navigate to the Compute Engine instance and note the Service account name under the 'API and identity management' section Navigate to the IAM service Find the binding between the service account used by the Compute Engine instance and the Admin role Remove the binding Create a new binding with a predefined or custom role without risky permissions, if necessary. Repeat if there is a binding of the service account with another Admin role [VULNERABILITY] Investigate, assess, prioritise, and patch high or critical vulnerabilities 1: Investigate the affected software or package. Understand what the vulnerability is, what it affects, and how it can potentially be exploited. 2: Determine the exploitability of the vulnerability based on your system's configurations and environment. For instance, if the vulnerable software is not currently running or if the package is not in use, it may not be exploitable. 3: Prioritise the vulnerabilities that can be exploited remotely, as they pose a higher risk. Once prioritised, apply patches or updates to fix the vulnerabilities. If patches are not immediately available, consider implementing temporary workarounds or mitigations to reduce the risk until a patch is released.
