# Unauthorized access risk due to a publicly exposed and vulnerable Azure Virtual Machine
Sev: High
Type: Detection
Cat: POSTURE
Module: CSPM
Assets: AZURE_VIRTUAL_MACHINE
Clouds: AZURE
FID: 60001012
FType: Unauthorized access risk due to a publicly exposed and vulnerable Azure Virtual Machine
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/unauthorized-access-risk-due-to-a-publicly-exposed-and-vulnerable-azure-virtual-machine

## Description

Publicly accessible Azure virtual machines with critical or high vulnerabilities pose a significant security risk. Exploitation could lead to data breaches, service disruptions, and lateral movement within the cloud environment. Attackers might scan for exposed VMs, identify known vulnerabilities using automated tools, and exploit them to gain unauthorized 'read', 'write', or 'execute' permissions. Successful exploitation compromises data confidentiality, integrity, and availability, potentially leading to significant financial and reputational damage. Mitigate this risk by ensuring all virtual machines have appropriate network security group rules restricting inbound and outbound traffic. Regular vulnerability scanning and patching are crucial. Implement principle of least privilege, granting only necessary permissions. Immediately restrict public access to vulnerable VMs using network security groups. Prioritize patching critical vulnerabilities. Regularly review and update security policies and configurations to prevent future exposures.

## Remediation

[INTERNET_EXPOSURE] Restrict access to Azure Virtual machine by modfying Inbound port rules Sign in to the Azure Portal using your Azure account credentials Navigate to the Virtual machine dashboard Identify the reported virtual machine that you want to restrict public access Navigate to the 'Networking' section Under 'Inbound port rules', click on inbound rules that have 'Source' having 'Any' or 'Internet' or IP addresses containing (0.0.0.0/0) Set the 'Source' to the 'IP addresses' and enter trusted IP address or CIDR range in 'Source IP addresses/CIDR ranges' Click 'Save' to apply the changes [VULNERABILITY] Investigate, assess, prioritize, and patch high or critical vulnerabilities 1: Investigate the affected software or package. Understand what the vulnerability is, what it affects, and how it can potentially be exploited. 2: Determine the exploitability of the vulnerability based on your system's configurations and environment. For instance, if the vulnerable software is not currently running or if the package is not in use, it may not be exploitable. 3: Prioritize the vulnerabilities that can be exploited remotely as they pose a higher risk. Once prioritized, apply patches or updates to fix the vulnerabilities. If patches are not immediately available, consider implementing temporary workarounds or mitigations to reduce the risk until a patch is released.
