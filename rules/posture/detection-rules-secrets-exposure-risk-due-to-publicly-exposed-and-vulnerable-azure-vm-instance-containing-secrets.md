# Secrets exposure risk due to publicly exposed and vulnerable Azure VM instance containing secrets
Sev: Critical
Type: Detection
Cat: POSTURE
Module: CSPM
Assets: AZURE_VIRTUAL_MACHINE
Clouds: AZURE
FID: 60001428
FType: Secrets exposure risk due to publicly exposed and vulnerable Azure VM instance containing secrets
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/secrets-exposure-risk-due-to-publicly-exposed-and-vulnerable-azure-vm-instance-containing-secrets

## Description

Publicly exposed and vulnerable Azure Virtual Machines containing secrets pose a significant security risk, enabling attackers to gain unauthorized access and escalate privileges. Attackers might exploit publicly accessible vulnerabilities on these VMs to gain initial access. Once inside, they can leverage exposed secrets, such as API keys or passwords, for further lateral movement and privilege escalation within the environment. This compromises sensitive data and system integrity. Mitigation involves promptly patching critical and high-severity vulnerabilities on all Azure VMs. Restricting network access to only necessary ports and IP addresses reduces the attack surface. Regularly reviewing and rotating secrets is crucial to limit the impact of any compromise. Implementing robust access controls, such as 'Contributor' or 'Reader' roles based on least privilege, further minimizes the risk. To prevent future occurrences, regularly scan for vulnerabilities using automated tools. Enforce a strong password policy and utilize secrets management solutions to securely store and access credentials. Proactively implement and enforce least privilege access controls for all users and services.

## Remediation

[INTERNET_EXPOSURE] Restrict access to Azure Virtual machine by modifying Inbound port rules Sign in to the Azure Portal using your Azure account credentials Navigate to the Virtual machine dashboard Identify the reported virtual machine that you want to restrict public access Navigate to the 'Networking' section Under 'Inbound port rules', click on inbound rules that have 'Source' having 'Any' or 'Internet' or IP addresses containing (0.0.0.0/0) Set the 'Source' to the 'IP addresses' and enter trusted IP address or CIDR range in 'Source IP addresses/CIDR ranges' Click 'Save' to apply the changes [SECRETS_EXPOSURE] Including sensitive secrets in a host filesystem poses significant security risks. It can lead to privilege escalation, unauthorised access, and application disruptions. Maintain a secure environment by removing secrets from hosts. [VULNERABILITY] Investigate, assess, prioritize, and patch high or critical vulnerabilities Investigate the affected software or package. Understand what the vulnerability is, what it affects, and how it can potentially be exploited. Determine the exploitability of the vulnerability based on your system's configurations and environment. For instance, if the vulnerable software is not currently running or if the package is not in use, it may not be exploitable. Prioritize the vulnerabilities that can be exploited remotely as they pose a higher risk. Once prioritized, apply patches or updates to fix the vulnerabilities. If patches are not immediately available, consider implementing temporary workarounds or mitigations to reduce the risk until a patch is released.
