# Remote code execution and lateral movement risk due to publicly exposed GCP Virtual Machine with overly permissive IAM role and known exploitable vulnerability [libwebp, CVE-2023-4863]
Sev: High
Type: Detection
Cat: POSTURE
Module: CSPM
Assets: GOOGLE_COMPUTE_ENGINE_VM_INSTANCE
Clouds: GCP
FID: 60001229
FType: Remote code execution and lateral movement risk due to publicly exposed GCP Virtual Machine with overly permissive IAM role and known exploitable vulnerability [libwebp, CVE-2023-4863]
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/remote-code-execution-and-lateral-movement-risk-due-to-publicly-exposed-gcp-virtual-machine-with

## Description

Publicly exposed GCP Virtual Machines with overly permissive IAM roles and the libwebp [CVE-2023-4863] vulnerability pose a significant remote code execution and lateral movement risk. Attackers could exploit the vulnerability to gain initial access. Exploiting CVE-2023-4863 allows attackers to execute arbitrary code. Overly permissive VM access grants extensive network control, facilitating lateral movement across the GCP environment. This combination enables attackers to compromise multiple systems and potentially exfiltrate sensitive data. Mitigation involves patching the vulnerability by updating libwebp. Restrict the IAM role to only necessary permissions, following the principle of least privilege. Ensure the VM is not publicly accessible; configure appropriate firewall rules. Immediately patch the libwebp vulnerability. Review and minimize the permissions, granting only required access. Restrict network access to the VM using firewalls. Regularly scan for vulnerabilities and enforce least privilege for all IAM roles.

## Remediation

[INTERNET_EXPOSURE] Restrict access to GCP VM instance by modifying VPC Firewall rules Log in to the GCP console Navigate to the Compute Engine dashboard Identify the reported VM instance that you want to restrict public access Under 'Network interfaces' section, click on the resource mentioned under 'Network' In 'VPC network details' page, go to 'FIREWALLS' tab Click on the firewall rules that allow unrestricted access (0.0.0.0/0) Select 'EDIT' under 'Source IPv4 ranges' remove (0.0.0.0/0) and add to the trusted IP address Click 'Save rules' to apply the changes [PERMISSION] Remediation steps: Log in to the GCP console 2. Navigate to the Compute Engine instance 3. Navigate to the IAM service 4. Find the binding between the service account used by the Compute Engine instance and the Admin role 5. Remove the binding 6. Create a new binding with predefined or custom role without risky permissions, if necessary. Repeat if there is a binding of the service account with another Admin role [VULNERABILITY] Identify and access the reported resource affected by CVE-2023-4863 Perform thorough backups of software configurations and data before applying updates Refer below given URL to obtain more details on the vulnerability and fix https://nvd.nist.gov/vuln/detail/CVE-2023-4863
