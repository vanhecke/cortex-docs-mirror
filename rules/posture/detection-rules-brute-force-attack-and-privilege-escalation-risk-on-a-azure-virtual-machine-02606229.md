# Brute force attack and privilege escalation risk on a publicly exposed Azure Virtual Machine with risky Key Vault management access
Sev: High
Type: Detection
Cat: POSTURE
Module: CSPM
Assets: AZURE_VIRTUAL_MACHINE
Clouds: AZURE
FID: 60001264
FType: Brute force attack and privilege escalation risk on a publicly exposed Azure Virtual Machine with risky Key Vault management access
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/brute-force-attack-and-privilege-escalation-risk-on-a-azure-virtual-machine-02606229

## Description

Publicly exposed Azure Virtual Machines using basic authentication and possessing 'Key Vault management access' are vulnerable to brute-force attacks and privilege escalation. Attackers could exploit this attack path to gain unauthorized access and potentially compromise sensitive data stored within Key Vault. Attackers can leverage publicly accessible credentials to perform brute-force attacks against the Virtual Machine. Successful authentication, combined with 'Key Vault management access', allows attackers to escalate privileges and access sensitive data or resources within Key Vault, leading to data breaches or unauthorized modifications. Mitigate this risk by immediately transitioning to SSH key authentication for all Azure Virtual Machines. Restrict public access to these Virtual Machines whenever possible; only expose them if absolutely necessary for legitimate business functions. Regularly review and minimize the permissions assigned to each Virtual Machine, adhering to the principle of least privilege. To break the attack chain, enforce SSH key authentication and remove public network access to the Azure Virtual Machine. Revoke the 'Key Vault management access' permission if it's not strictly required. Implementing these measures significantly reduces the likelihood of successful brute-force attacks and privilege escalation.

## Remediation

[INTERNET_EXPOSURE] Restrict access to Azure Virtual machine by modfying Inbound port rules Sign in to the Azure Portal using your Azure account credentials Navigate to the Virtual machine dashboard Identify the reported virtual machine that you want to restrict public access Navigate to the 'Networking' section Under 'Inbound port rules', click on inbound rules that have 'Source' having 'Any' or 'Internet' or IP addresses containing (0.0.0.0/0) Set the 'Source' to the 'IP addresses' and enter trusted IP address or CIDR range in 'Source IP addresses/CIDR ranges' Click 'Save' to apply the changes [MISCONFIGURATION] To configure existing Azure Virtual machine with SSH key authentication, Follow below URL: https://learn.microsoft.com/en-us/azure/virtual-machines/extensions/vmaccess#update-ssh-key If changes are not reflecting you may need to take backup, You may need to create new virtual machine with SSH key based authentication and delete the reported virtual machine. [PERMISSION] Remediation steps: Sign in to Azure Management Console 2. Navigate to Azure Subscriptions blade at https://portal.azure.com/#blade/Microsoft_Azure_Billing/SubscriptionsBlade 3. Click on the Azure cloud subscription that you want to examine 4. Navigate to the “Resources” 5. FInd the violating VM 6. In the navigation panel, choose Access control (IAM) and select the Role Assignments tab to access the role bindings available for the selected subscription 7. Find the assignment between the VM and the role with permissions to Microsoft KeyVault 8. Remove the assignment 9. Create a new assignment with a built-in or custom role without risky permissions, if necessary
