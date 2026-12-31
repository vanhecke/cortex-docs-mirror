# Remote code execution and lateral movement risk due to publicly exposed Azure virtual machine with overly permissive IAM role and known exploitable vulnerability [libwebp, CVE-2023-4863]
Sev: High
Type: Detection
Cat: POSTURE
Module: CSPM
Assets: AZURE_VIRTUAL_MACHINE
Clouds: AZURE
FID: 60001228
FType: Remote code execution and lateral movement risk due to publicly exposed Azure virtual machine with overly permissive IAM role and known exploitable vulnerability [libwebp, CVE-2023-4863]
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/remote-code-execution-and-lateral-movement-risk-due-to-publicly-exposed-azure-virtual-machine

## Description

Publicly accessible Azure Virtual Machines with overly permissive IAM roles and the libwebp vulnerability (CVE-2023-4863) risk remote code execution and lateral movement within your infrastructure. Attackers can exploit the vulnerability to gain initial access. This, coupled with excessive permissions, enables them to execute arbitrary code and move laterally, compromising other resources. An attacker could scan for publicly exposed VMs, identify the vulnerability, and exploit it to gain remote code execution. With excessive permissions, they could then create new accounts, access sensitive data, or deploy malware across the environment, resulting in data breaches, service disruption, and significant financial losses. Mitigate this risk by immediately patching the libwebp vulnerability. Restrict the IAM role to the principle of least privilege, granting only necessary permissions. Ensure the VM is not publicly accessible by configuring appropriate network security rules and removing unnecessary network openings. Implement robust network segmentation and regularly scan for vulnerabilities. Review and minimize permissions assigned to all VM roles. Prioritize patching known vulnerabilities, especially critical ones like CVE-2023-4863. Immediately address any publicly exposed VMs.

## Remediation

[INTERNET_EXPOSURE] Restrict access to Azure Virtual machine by modfying Inbound port rules Sign in to the Azure Portal using your Azure account credentials Navigate to the Virtual machine dashboard Identify the reported virtual machine that you want to restrict public access Navigate to the 'Networking' section Under 'Inbound port rules', click on inbound rules that have 'Source' having 'Any' or 'Internet' or IP addresses containing (0.0.0.0/0) Set the 'Source' to the 'IP addresses' and enter trusted IP address or CIDR range in 'Source IP addresses/CIDR ranges' Click 'Save' to apply the changes [PERMISSION] Remediation steps: Sign in to Azure Management Console 2. Navigate to Azure Subscriptions blade at https://portal.azure.com/#blade/Microsoft_Azure_Billing/SubscriptionsBlade 3. Click on the Azure cloud subscription that you want to examine 4. Navigate to the “Resources” 5. FInd the violating VM 6. In the navigation panel, choose Access control (IAM) and select the Role Assignments tab to access the role bindings available for the selected subscription 7. Find the assignment between the VM and the role with permissions to Microsoft KeyVault 8. Remove the assignment 9. Create a new assignment with a built-in or custom role without risky permissions, if necessary [VULNERABILITY] Identify and access the reported resource affected by CVE-2023-4863 Perform thorough backups of software configurations and data before applying updates Refer below given URL to obtain more details on the vulnerability and fix https://nvd.nist.gov/vuln/detail/CVE-2023-4863
