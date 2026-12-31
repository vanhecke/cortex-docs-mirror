# Brute force attack risk on a publicly exposed Azure Virtual Machine with risky storage account permissions
Sev: High
Type: Detection
Cat: POSTURE
Module: CSPM
Assets: AZURE_VIRTUAL_MACHINE
Clouds: AZURE
FID: 60001268
FType: Brute force attack risk on a publicly exposed Azure Virtual Machine with risky storage account permissions
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/brute-force-attack-risk-on-a-publicly-exposed-azure-virtual-machine-with-risky-storage-account

## Description

Publicly exposed Azure Virtual Machines using basic authentication and possessing risky storage account permissions are vulnerable to brute-force attacks, potentially leading to data breaches and unauthorized access. Attackers could exploit this attack path by attempting brute-force logins on the publicly accessible Virtual Machine. Successful compromise allows access to storage accounts with permissions like 'Microsoft.Storage/storageAccounts/write', enabling data exfiltration or modification. This poses significant risks to data confidentiality and integrity. Mitigation involves disabling basic authentication and enforcing SSH key authentication for all Azure Virtual Machines. Restricting network access to the Virtual Machine to only authorized IP addresses or virtual networks reduces the attack surface. Regularly review and revoke unnecessary storage account permissions granted to the Virtual Machine. Immediately disable basic authentication and enable SSH key authentication. Restrict public network access to the Azure Virtual Machine. Revoke all unnecessary storage account permissions assigned to the Virtual Machine. Regularly review and update security settings.

## Remediation

[INTERNET_EXPOSURE] Restrict access to Azure Virtual machine by modfying Inbound port rules Sign in to the Azure Portal using your Azure account credentials Navigate to the Virtual machine dashboard Identify the reported virtual machine that you want to restrict public access Navigate to the 'Networking' section Under 'Inbound port rules', click on inbound rules that have 'Source' having 'Any' or 'Internet' or IP addresses containing (0.0.0.0/0) Set the 'Source' to the 'IP addresses' and enter trusted IP address or CIDR range in 'Source IP addresses/CIDR ranges' Click 'Save' to apply the changes [MISCONFIGURATION] To configure existing Azure Virtual machine with SSH key authentication, Follow below URL: https://learn.microsoft.com/en-us/azure/virtual-machines/extensions/vmaccess#update-ssh-key If changes are not reflecting you may need to take backup, You may need to create new virtual machine with SSH key based authentication and delete the reported virtual machine. [PERMISSION] Remediation steps: Sign in to Azure Management Console 2. Navigate to Azure Subscriptions blade at https://portal.azure.com/#blade/Microsoft_Azure_Billing/SubscriptionsBlade 3. Click on the Azure cloud subscription that you want to examine 4. Navigate to the 'Resources' 5. FInd the violating VM 6. In the navigation panel, choose Access control (IAM) and select the Role Assignments tab to access the role bindings available for the selected subscription 7. Find the assignment between the VM and the role with permissions to Microsoft KeyVault 8. Remove the assignment 9. Create a new assignment with a built-in or custom role without risky permissions, if necessary
