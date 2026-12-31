# Privilege escalation risk due to a publicly exposed and vulnerable GCP VM instance with service account impersonation permissions
Sev: Critical
Type: Detection
Cat: POSTURE
Module: CSPM
Assets: GOOGLE_COMPUTE_ENGINE_VM_INSTANCE
Clouds: GCP
FID: 60001036
FType: Privilege escalation risk due to a publicly exposed and vulnerable GCP VM instance with service account impersonation permissions
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/privilege-escalation-risk-due-to-a-publicly-exposed-and-vulnerable-gcp-vm-instance-with-service

## Description

Publicly exposed Google Cloud Platform (GCP) virtual machines (VMs) with 'iam.serviceAccounts.actAs' or similar permissions allow attackers to escalate privileges. Malicious actors can exploit vulnerabilities in these publicly accessible VMs to gain initial access. Attackers exploit known vulnerabilities to compromise a VM. Successful exploitation grants them access. Existing permissions, such as 'iam.serviceAccounts.getAccessToken', then enable them to impersonate service accounts and gain elevated privileges within the GCP environment, potentially leading to data breaches or unauthorized resource modifications. Mitigate this risk by regularly scanning VMs for vulnerabilities and patching them promptly. Restrict public access to VMs whenever possible, using firewalls and internal networks. Implement the principle of least privilege, granting service accounts only the necessary permissions. Immediately revoke excessive permissions from affected VMs. Implement a robust vulnerability management program and regularly review and minimize service account permissions. Restrict network access to VMs through firewalls and private networks.

## Remediation

[INTERNET_EXPOSURE] Restrict access to GCP VM instance by modifying VPC Firewall rules Log in to the GCP console Navigate to the Compute Engine dashboard Identify the reported VM instance that you want to restrict public access Under 'Network interfaces' section, click on the resource mentioned under 'Network' In 'VPC network details' page, go to 'FIREWALLS' tab Click on the firewall rules that allow unrestricted access (0.0.0.0/0) Select 'EDIT' under 'Source IPv4 ranges' remove (0.0.0.0/0) and add to the trusted IP address Click 'Save rules' to apply the changes [PERMISSION] Remediation steps: Log in to the GCP console 2. Navigate to the Compute Engine instance 3. Navigate to the IAM service 4. Find the binding between the service account used by the Compute Engine instance and the Admin role 5. Remove the binding 6. Create a new binding with predefined or custom role without risky permissions, if necessary. Repeat if there is a binding of the service account with another Admin role [VULNERABILITY] Investigate, assess, prioritize, and patch high or critical vulnerabilities 1: Investigate the affected software or package. Understand what the vulnerability is, what it affects, and how it can potentially be exploited. 2: Determine the exploitability of the vulnerability based on your system's configurations and environment. For instance, if the vulnerable software is not currently running or if the package is not in use, it may not be exploitable. 3: Prioritize the vulnerabilities that can be exploited remotely as they pose a higher risk. Once prioritized, apply patches or updates to fix the vulnerabilities. If patches are not immediately available, consider implementing temporary workarounds or mitigations to reduce the risk until a patch is released.
