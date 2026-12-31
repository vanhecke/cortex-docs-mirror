# Privilege escalation and lateral movement risk due to a publicly exposed and vulnerable Azure Virtual Machine assigned with privilege role permissions
Sev: Critical
Type: Detection
Cat: POSTURE
Module: CSPM
Assets: AZURE_VIRTUAL_MACHINE
Clouds: AZURE
FID: 60001424
FType: Privilege escalation and lateral movement risk due to a publicly exposed and vulnerable Azure Virtual Machine assigned with privilege role permissions
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/privilege-escalation-and-lateral-movement-risk-due-to-a-azure-virtual-machine-4c637c74

## Description

Publicly exposed, vulnerable Azure Virtual Machines with privileged role assignments pose a significant security risk. Attackers could exploit this attack path to gain initial access and escalate privileges. Malicious actors might exploit vulnerabilities in publicly accessible Azure Virtual Machines. These machines, if assigned privileged roles, allow attackers to elevate their privileges, potentially gaining control of the entire environment. This could lead to data breaches, service disruptions, and significant financial losses. Mitigate this risk by promptly patching vulnerabilities and removing unnecessary privileged role assignments from the Azure Virtual Machines. Restricting public access to these machines is crucial; implement network segmentation and least privilege access controls. Immediately remediate critical and high vulnerabilities on the affected Azure Virtual Machines. Remove unnecessary privileged roles. Implement strong network security controls to prevent public access and enforce least privilege access.

## Remediation

[INTERNET_EXPOSURE] Restrict access to Azure Virtual machine by modifying Inbound port rules Sign in to the Azure Portal using your Azure account credentials Navigate to the Virtual machine dashboard Identify the reported virtual machine that you want to restrict public access Navigate to the 'Networking' section Under 'Inbound port rules', click on inbound rules that have 'Source' having 'Any' or 'Internet' or IP addresses containing (0.0.0.0/0) Set the 'Source' to the 'IP addresses' and enter trusted IP address or CIDR range in 'Source IP addresses/CIDR ranges' Click 'Save' to apply the changes. [PERMISSION] Sign in to Azure Console 2.Navigate to the Compute instance, and remove the attached role, or edit it and remove the excessive permissions. [VULNERABILITY] Investigate, assess, prioritize, and patch high or critical vulnerabilities 1: Investigate the affected software or package. Understand what the vulnerability is, what it affects, and how it can potentially be exploited. 2: Determine the exploitability of the vulnerability based on your system's configurations and environment. For instance, if the vulnerable software is not currently running or if the package is not in use, it may not be exploitable. 3: Prioritize the vulnerabilities that can be exploited remotely as they pose a higher risk. Once prioritized, apply patches or updates to fix the vulnerabilities. If patches are not immediately available, consider implementing temporary workarounds or mitigations to reduce the risk until a patch is released.
