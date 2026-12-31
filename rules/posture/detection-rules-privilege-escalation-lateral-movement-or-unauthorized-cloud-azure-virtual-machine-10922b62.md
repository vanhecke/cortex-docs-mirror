# Privilege escalation, lateral movement or unauthorized cloud account actions risk due to a publicly exposed and vulnerable Azure Virtual Machine with Azure built-in roles Owner permissions
Sev: Critical
Type: Detection
Cat: POSTURE
Module: CSPM
Assets: AZURE_VIRTUAL_MACHINE
Clouds: AZURE
FID: 60001042
FType: Privilege escalation, lateral movement or unauthorized cloud account actions risk due to a publicly exposed and vulnerable Azure Virtual Machine with Azure built-in roles Owner permissions
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/privilege-escalation-lateral-movement-or-unauthorized-cloud-azure-virtual-machine-10922b62

## Description

Publicly exposed Azure Virtual Machines with 'Owner' permissions pose a significant security risk, enabling attackers to exploit vulnerabilities for unauthorized access and privilege escalation within the cloud environment. Attackers can exploit publicly accessible vulnerabilities on these VMs to gain initial access. The 'Owner' role grants complete control, facilitating privilege escalation, lateral movement to other resources, and unauthorized actions across the cloud account. This broad access significantly increases the potential impact of a compromise. Mitigate this risk by immediately restricting public access to vulnerable VMs. Implement a least privilege access model, assigning only the necessary permissions to each VM and user. Regularly review and update assigned roles to ensure they align with operational needs. Prioritize patching critical and high vulnerabilities. Regular security scans and vulnerability assessments are crucial. Implement robust network segmentation to limit the blast radius of a potential compromise.

## Remediation

[INTERNET_EXPOSURE] Restrict access to Azure Virtual machine by modfying Inbound port rules Sign in to the Azure Portal using your Azure account credentials Navigate to the Virtual machine dashboard Identify the reported virtual machine that you want to restrict public access Navigate to the 'Networking' section Under 'Inbound port rules', click on inbound rules that have 'Source' having 'Any' or 'Internet' or IP addresses containing (0.0.0.0/0) Set the 'Source' to the 'IP addresses' and enter trusted IP address or CIDR range in 'Source IP addresses/CIDR ranges' Click 'Save' to apply the changes [PERMISSION] Remediation steps: Sign in to Azure Management Console 2. Navigate to Azure Subscriptions blade at https://portal.azure.com/#blade/Microsoft_Azure_Billing/SubscriptionsBlade 3. Click on the Azure cloud subscription that you want to examine 4. In the navigation panel, choose Access control (IAM) and select the Roles tab to access the role definitions available for the selected subscription 5. Select BuiltInRole option from the Type dropdown list to return all custom roles available 6. Click on the 'Owner' definition role that you want to examine and select the Assignments tab to view all the assignments associated with the selected role 7. Remove VM from the list [VULNERABILITY] Investigate, assess, prioritize, and patch high or critical vulnerabilities 1: Investigate the affected software or package. Understand what the vulnerability is, what it affects, and how it can potentially be exploited. 2: Determine the exploitability of the vulnerability based on your system's configurations and environment. For instance, if the vulnerable software is not currently running or if the package is not in use, it may not be exploitable. 3: Prioritize the vulnerabilities that can be exploited remotely as they pose a higher risk. Once prioritized, apply patches or updates to fix the vulnerabilities. If patches are not immediately available, consider implementing temporary workarounds or mitigations to reduce the risk until a patch is released.
