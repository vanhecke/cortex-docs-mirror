# Brute force attack and privilege escalation risk on a publicly exposed Azure Virtual Machine with risky permissions
Sev: High
Type: Detection
Cat: POSTURE
Module: CSPM
Assets: AZURE_VIRTUAL_MACHINE
Clouds: AZURE
FID: 60001263
FType: Brute force attack and privilege escalation risk on a publicly exposed Azure Virtual Machine with risky permissions
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/brute-force-attack-and-privilege-escalation-risk-on-a-azure-virtual-machine-2d95fd5c

## Description

Publicly exposed Azure Virtual Machines using basic authentication with excessive permissions pose a significant security risk. Attackers can exploit this attack path by employing brute-force techniques to gain unauthorized access. Risky permissions then facilitate privilege escalation, enabling further malicious actions within the cloud environment. Attackers could leverage this attack path by attempting brute-force attacks against the Virtual Machine's basic authentication. Successful login grants access, and the excessive 'Microsoft.AzureActiveDirectory/b2cDirectories/write', 'Microsoft.ManagedIdentity/userAssignedIdentities/write', and other listed permissions allow privilege escalation and unauthorized actions. This compromises data confidentiality, integrity, and availability. Mitigation involves transitioning from basic authentication to SSH key-based authentication for all Virtual Machines. This significantly increases the difficulty of brute-force attacks. Regularly reviewing and minimizing assigned permissions to only those strictly necessary for the Virtual Machine's operational role is crucial. This principle of least privilege reduces the impact of a successful compromise. To immediately reduce risk, disable basic authentication and enforce SSH key authentication on all exposed Virtual Machines. Restrict public access where possible, and conduct a thorough review of assigned permissions, revoking any unnecessary ones. Regularly audit permissions and access to minimize the attack surface.

## Remediation

[INTERNET_EXPOSURE] Restrict access to Azure Virtual machine by modfying Inbound port rules Sign in to the Azure Portal using your Azure account credentials Navigate to the Virtual machine dashboard Identify the reported virtual machine that you want to restrict public access Navigate to the 'Networking' section Under 'Inbound port rules', click on inbound rules that have 'Source' having 'Any' or 'Internet' or IP addresses containing (0.0.0.0/0) Set the 'Source' to the 'IP addresses' and enter trusted IP address or CIDR range in 'Source IP addresses/CIDR ranges' Click 'Save' to apply the changes [MISCONFIGURATION] To configure existing Azure Virtual machine with SSH key authentication, Follow below URL: https://learn.microsoft.com/en-us/azure/virtual-machines/extensions/vmaccess#update-ssh-key If changes are not reflecting you may need to take backup, You may need to create new virtual machine with SSH key based authentication and delete the reported virtual machine. [PERMISSION] Remediation steps: Sign in to Azure Management Console 2. Navigate to Azure Subscriptions blade at https://portal.azure.com/#blade/Microsoft_Azure_Billing/SubscriptionsBlade 3. Click on the Azure cloud subscription that you want to examine 4. Navigate to the “Resources” 5. FInd the violating VM 6. In the navigation panel, choose Access control (IAM) and select the Role Assignments tab to access the role bindings available for the selected subscription 7. Find the assignment between the VM and the role with permissions to Microsoft KeyVault 8. Remove the assignment 9. Create a new assignment with a built-in or custom role without risky permissions, if necessary
