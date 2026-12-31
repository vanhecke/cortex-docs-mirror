# Lateral movement and unauthorized command execution risk due to a publicly exposed and vulnerable Azure Virtual Machine with Run Commands permissions
Sev: Critical
Type: Detection
Cat: POSTURE
Module: CSPM
Assets: AZURE_VIRTUAL_MACHINE
Clouds: AZURE
FID: 60001044
FType: Lateral movement and unauthorized command execution risk due to a publicly exposed and vulnerable Azure Virtual Machine with Run Commands permissions
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/lateral-movement-and-unauthorized-command-execution-risk-due-to-a-publicly-exposed-and

## Description

Publicly exposed Azure Virtual Machines with 'Microsoft.Compute/virtualMachines/runCommands/write' and 'Microsoft.Compute/virtualMachines/runCommand/action' permissions pose a significant lateral movement and unauthorized command execution risk. Malicious actors can exploit publicly accessible vulnerabilities to gain initial access. Attackers could leverage these vulnerabilities to compromise the virtual machine. Successful exploitation, coupled with the presence of 'runCommands' permissions, allows them to execute arbitrary commands. This facilitates lateral movement within the cloud environment, potentially impacting other resources. Mitigation involves removing unnecessary 'runCommands' permissions from vulnerable virtual machines. Prioritize patching known vulnerabilities to eliminate exploitation vectors. Restricting public network access to these VMs is crucial for preventing initial compromise. Immediately revoke 'runCommands' permissions where not required. Patch critical and high vulnerabilities. Ensure only authorized network traffic can reach these virtual machines. Regularly review and minimize permission grants.

## Remediation

[INTERNET_EXPOSURE] Restrict access to Azure Virtual machine by modfying Inbound port rules Sign in to the Azure Portal using your Azure account credentials Navigate to the Virtual machine dashboard Identify the reported virtual machine that you want to restrict public access Navigate to the 'Networking' section Under 'Inbound port rules', click on inbound rules that have 'Source' having 'Any' or 'Internet' or IP addresses containing (0.0.0.0/0) Set the 'Source' to the 'IP addresses' and enter trusted IP address or CIDR range in 'Source IP addresses/CIDR ranges' Click 'Save' to apply the changes [PERMISSION] Remediation steps: Sign in to Azure Management Console 2. Navigate to Azure Subscriptions blade at https://portal.azure.com/#blade/Microsoft_Azure_Billing/SubscriptionsBlade 3. Click on the Azure cloud subscription that you want to examine 4. Navigate to the “Resources” 5. FInd the violating VM 6. In the navigation panel, choose Access control (IAM) and select the Role Assignments tab to access the role bindings available for the selected subscription 7. Find the assignment between the VM and the role with risky permissions 8. Remove the assignment 9. Create a new assignment with a built-in or custom role without risky permissions, if necessary [VULNERABILITY] Investigate, assess, prioritize, and patch high or critical vulnerabilities 1: Investigate the affected software or package. Understand what the vulnerability is, what it affects, and how it can potentially be exploited. 2: Determine the exploitability of the vulnerability based on your system's configurations and environment. For instance, if the vulnerable software is not currently running or if the package is not in use, it may not be exploitable. 3: Prioritize the vulnerabilities that can be exploited remotely as they pose a higher risk. Once prioritized, apply patches or updates to fix the vulnerabilities. If patches are not immediately available, consider implementing temporary workarounds or mitigations to reduce the risk until a patch is released.
