# Privilege escalation and lateral movement risk due to a publicly exposed and vulnerable Azure Virtual Machine assigned with privilege managed identity permission
Sev: Critical
Type: Detection
Cat: POSTURE
Module: CSPM
Assets: AZURE_VIRTUAL_MACHINE
Clouds: AZURE
FID: 60001423
FType: Privilege escalation and lateral movement risk due to a publicly exposed and vulnerable Azure Virtual Machine assigned with privilege managed identity permission
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/privilege-escalation-and-lateral-movement-risk-due-to-a-azure-virtual-machine-8ef93b68

## Description

A publicly exposed, vulnerable Azure Virtual Machine with a privileged managed identity poses a significant risk of privilege escalation and lateral movement. Attackers could exploit this attack path to gain initial access and leverage the managed identity's permissions for unauthorized actions. Attackers might exploit vulnerabilities in the exposed Virtual Machine to gain initial access. Successful exploitation, combined with the elevated privileges granted by the managed identity, allows attackers to perform actions beyond their intended scope, potentially leading to data breaches or system compromise. This could facilitate further lateral movement within the cloud environment. Mitigate this risk by immediately patching all critical and high vulnerabilities on the Virtual Machine. Restrict public access to the Virtual Machine through appropriate network security configurations, such as firewalls and network segmentation. Review and minimize the 'Contributor' permission assigned to the managed identity, granting only the least privileges necessary. To break the attack chain, promptly remediate all identified vulnerabilities. Restrict public access to the Virtual Machine. Implement the principle of least privilege by reviewing and minimizing the permissions associated with the managed identity assigned to the Virtual Machine.

## Remediation

[INTERNET_EXPOSURE] Restrict access to Azure Virtual machine by modifying Inbound port rules Sign in to the Azure Portal using your Azure account credentials Navigate to the Virtual machine dashboard Identify the reported virtual machine that you want to restrict public access Navigate to the 'Networking' section Under 'Inbound port rules', click on inbound rules that have 'Source' having 'Any' or 'Internet' or IP addresses containing (0.0.0.0/0) Set the 'Source' to the 'IP addresses' and enter trusted IP address or CIDR range in 'Source IP addresses/CIDR ranges' Click 'Save' to apply the changes. [PERMISSION] Sign in to Azure Console 2.Navigate to the Compute instance, and remove the attached role, or edit it and remove the excessive permissions. [VULNERABILITY] Investigate, assess, prioritize, and patch high or critical vulnerabilities 1: Investigate the affected software or package. Understand what the vulnerability is, what it affects, and how it can potentially be exploited. 2: Determine the exploitability of the vulnerability based on your system's configurations and environment. For instance, if the vulnerable software is not currently running or if the package is not in use, it may not be exploitable. 3: Prioritize the vulnerabilities that can be exploited remotely as they pose a higher risk. Once prioritized, apply patches or updates to fix the vulnerabilities. If patches are not immediately available, consider implementing temporary workarounds or mitigations to reduce the risk until a patch is released.
