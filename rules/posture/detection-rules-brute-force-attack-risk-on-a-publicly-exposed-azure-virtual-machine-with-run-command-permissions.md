# Brute force attack risk on a publicly exposed Azure Virtual Machine with run command permissions
Sev: High
Type: Detection
Cat: POSTURE
Module: CSPM
Assets: AZURE_VIRTUAL_MACHINE
Clouds: AZURE
FID: 60001267
FType: Brute force attack risk on a publicly exposed Azure Virtual Machine with run command permissions
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/brute-force-attack-risk-on-a-publicly-exposed-azure-virtual-machine-with-run-command-permissions

## Description

Publicly exposed Azure Virtual Machines using basic authentication and possessing 'Microsoft.Compute/virtualMachines/runCommands/write' and 'Microsoft.Compute/virtualMachines/runCommand/action' permissions are vulnerable to brute-force attacks. Attackers could exploit this attack path by attempting numerous login credentials. Successful brute-forcing, coupled with 'run command' permissions, grants attackers control over the Virtual Machine, potentially enabling lateral movement within the cloud environment. This poses a significant risk of data breaches and unauthorized resource access. Mitigate this risk by immediately disabling or removing unnecessary 'Microsoft.Compute/virtualMachines/runCommands/write' and 'Microsoft.Compute/virtualMachines/runCommand/action' permissions. Prioritize transitioning to SSH key authentication instead of basic authentication for enhanced security. Restricting public access to these Virtual Machines further strengthens the security posture. To avoid future occurrences, regularly review and revoke excessive permissions. Implement strong password policies and multi-factor authentication. Continuously monitor for unauthorized access attempts and promptly address any suspicious activity.

## Remediation

[INTERNET_EXPOSURE] Restrict access to Azure Virtual machine by modfying Inbound port rules Sign in to the Azure Portal using your Azure account credentials Navigate to the Virtual machine dashboard Identify the reported virtual machine that you want to restrict public access Navigate to the 'Networking' section Under 'Inbound port rules', click on inbound rules that have 'Source' having 'Any' or 'Internet' or IP addresses containing (0.0.0.0/0) Set the 'Source' to the 'IP addresses' and enter trusted IP address or CIDR range in 'Source IP addresses/CIDR ranges' Click 'Save' to apply the changes [MISCONFIGURATION] To configure existing Azure Virtual machine with SSH key authentication, Follow below URL: https://learn.microsoft.com/en-us/azure/virtual-machines/extensions/vmaccess#update-ssh-key If changes are not reflecting you may need to take backup, You may need to create new virtual machine with SSH key based authentication and delete the reported virtual machine. [PERMISSION] Remediation steps: Sign in to Azure Management Console 2. Navigate to Azure Subscriptions blade at https://portal.azure.com/#blade/Microsoft_Azure_Billing/SubscriptionsBlade 3. Click on the Azure cloud subscription that you want to examine 4. Navigate to the “Resources” 5. FInd the violating VM 6. In the navigation panel, choose Access control (IAM) and select the Role Assignments tab to access the role bindings available for the selected subscription 7. Find the assignment between the VM and the role with risky permissions 8. Remove the assignment 9. Create a new assignment with a built-in or custom role without risky permissions, if necessary
