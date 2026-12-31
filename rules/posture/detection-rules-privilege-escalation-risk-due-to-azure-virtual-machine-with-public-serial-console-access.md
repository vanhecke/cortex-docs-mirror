# Privilege escalation risk due to Azure Virtual machine with public serial console access
Sev: High
Type: Detection
Cat: POSTURE
Module: CSPM
Assets: AZURE_VIRTUAL_MACHINE
Clouds: AZURE
FID: 60001245
FType: Privilege escalation risk due to Azure Virtual machine with public serial console access
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/privilege-escalation-risk-due-to-azure-virtual-machine-with-public-serial-console-access

## Description

Azure Virtual Machines with public serial console access pose a privilege escalation risk, enabling attackers to gain unauthorized access and perform malicious actions. Attackers could exploit this attack path by accessing the public serial console, gaining initial access to the Virtual Machine. Risky permissions, such as 'Microsoft.AzureActiveDirectory/b2cDirectories/write' and others listed in the original description, could then be leveraged for further escalation of privileges within the cloud environment. This could lead to data breaches, unauthorized resource modification, or complete account compromise. Mitigation involves disabling public access to the serial console on all Azure Virtual Machines. This immediately restricts the initial attack vector. Regularly review and minimize the permissions assigned to Virtual Machines, ensuring only necessary access is granted. Employ the principle of least privilege to reduce the potential impact of any compromise. To prevent this, immediately disable public serial console access for all Azure Virtual Machines. Regularly audit and restrict permissions assigned to these machines, adhering to the principle of least privilege. Implement robust monitoring to detect suspicious activity and promptly respond to any alerts.

## Remediation

[PUBLIC_ACCESS] Log in to the Azure portal Navigate to Virtual machines Click on the reported Virtual machine Under Help section, Click on 'Boot diagnostics' Click on 'Settings' Set Status to 'Disable' Clcik on Apply to save your changes [PERMISSION] Remediation steps: Sign in to Azure Management Console 2. Navigate to Azure Subscriptions blade at https://portal.azure.com/#blade/Microsoft_Azure_Billing/SubscriptionsBlade 3. Click on the Azure cloud subscription that you want to examine 4. Navigate to the “Resources” 5. FInd the violating VM 6. In the navigation panel, choose Access control (IAM) and select the Role Assignments tab to access the role bindings available for the selected subscription 7. Find the assignment between the VM and the role with permissions to Microsoft KeyVault 8. Remove the assignment 9. Create a new assignment with a built-in or custom role without risky permissions, if necessary
