# Brute force attack risk on a publicly exposed Azure Virtual Machine with Owner permissions
Sev: High
Type: Detection
Cat: POSTURE
Module: CSPM
Assets: AZURE_VIRTUAL_MACHINE
Clouds: AZURE
FID: 60001265
FType: Brute force attack risk on a publicly exposed Azure Virtual Machine with Owner permissions
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/brute-force-attack-risk-on-a-publicly-exposed-azure-virtual-machine-with-owner-permissions

## Description

Publicly exposed Azure Virtual Machines using basic authentication with built-in role of Owner permissions are vulnerable to brute-force attacks, granting attackers complete control. Attackers could exploit this attack path by attempting numerous password combinations against the Virtual Machine's basic authentication. Successful compromise grants 'Owner' privileges, enabling complete control over the Virtual Machine and potentially the entire Azure subscription. This allows attackers to exfiltrate data, deploy malware, or launch further attacks. Mitigate this risk by disabling basic authentication and enforcing SSH key-based authentication for all Azure Virtual Machines. Restricting public access to only essential Virtual Machines and implementing network security groups (NSGs) further reduces the attack surface. This multi-layered approach significantly reduces the likelihood of successful brute-force attacks. Immediately disable basic authentication and enable SSH key authentication on all affected Virtual Machines. Restrict public access through NSGs. Regularly review and minimize assigned roles to adhere to the principle of least privilege.

## Remediation

[INTERNET_EXPOSURE] Restrict access to Azure Virtual machine by modfying Inbound port rules Sign in to the Azure Portal using your Azure account credentials Navigate to the Virtual machine dashboard Identify the reported virtual machine that you want to restrict public access Navigate to the 'Networking' section Under 'Inbound port rules', click on inbound rules that have 'Source' having 'Any' or 'Internet' or IP addresses containing (0.0.0.0/0) Set the 'Source' to the 'IP addresses' and enter trusted IP address or CIDR range in 'Source IP addresses/CIDR ranges' Click 'Save' to apply the changes [MISCONFIGURATION] To configure existing Azure Virtual machine with SSH key authentication, Follow below URL: https://learn.microsoft.com/en-us/azure/virtual-machines/extensions/vmaccess#update-ssh-key If changes are not reflecting you may need to take backup, You may need to create new virtual machine with SSH key based authentication and delete the reported virtual machine. [PERMISSION] Remediation steps: Sign in to Azure Management Console 2. Navigate to Azure Subscriptions blade at https://portal.azure.com/#blade/Microsoft_Azure_Billing/SubscriptionsBlade 3. Click on the Azure cloud subscription that you want to examine 4. In the navigation panel, choose Access control (IAM) and select the Roles tab to access the role definitions available for the selected subscription 5. Select BuiltInRole option from the Type dropdown list to return all custom roles available 6. Click on the 'Owner' definition role that you want to examine and select the Assignments tab to view all the assignments associated with the selected role 7. Remove VM from the list
