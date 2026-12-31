# Unauthorized access risk due to a publicly exposed and vulnerable GCP VM instance
Sev: High
Type: Detection
Cat: POSTURE
Module: CSPM
Assets: GOOGLE_COMPUTE_ENGINE_VM_INSTANCE
Clouds: GCP
FID: 60001031
FType: Unauthorized access risk due to a publicly exposed and vulnerable GCP VM instance
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/unauthorized-access-risk-due-to-a-publicly-exposed-and-vulnerable-gcp-vm-instance

## Description

Publicly accessible Google Cloud Platform (GCP) virtual machine (VM) instances with known vulnerabilities pose a significant security risk. Exploitable vulnerabilities allow unauthorized access, potentially leading to data breaches, service disruptions, and lateral movement within the cloud environment. Attackers can scan for publicly exposed VMs and leverage known vulnerabilities using automated tools. Successful exploitation grants attackers complete control over the compromised VM, enabling data exfiltration, malware deployment, and further attacks against internal resources. This risk is heightened by the ease of access presented by a publicly exposed system. Mitigate this risk by ensuring all VMs have appropriate firewall rules restricting inbound access to only necessary ports and IP addresses. Regularly patch and update operating systems and applications to address known vulnerabilities. Implement robust intrusion detection and prevention systems to monitor and respond to suspicious activity. Immediately review and adjust firewall rules to restrict public access to vulnerable VMs. Prioritize patching critical and high-severity vulnerabilities. Regularly scan for vulnerabilities and misconfigurations to proactively identify and address potential weaknesses.

## Remediation

[INTERNET_EXPOSURE] Restrict access to GCP VM instance by modifying VPC Firewall rules Log in to the GCP console Navigate to the Compute Engine dashboard Identify the reported VM instance that you want to restrict public access Under 'Network interfaces' section, click on the resource mentioned under 'Network' In 'VPC network details' page, go to 'FIREWALLS' tab Click on the firewall rules that allow unrestricted access (0.0.0.0/0) Select 'EDIT' under 'Source IPv4 ranges' remove (0.0.0.0/0) and add to the trusted IP address Click 'Save rules' to apply the changes [VULNERABILITY] Investigate, assess, prioritize, and patch high or critical vulnerabilities 1: Investigate the affected software or package. Understand what the vulnerability is, what it affects, and how it can potentially be exploited. 2: Determine the exploitability of the vulnerability based on your system's configurations and environment. For instance, if the vulnerable software is not currently running or if the package is not in use, it may not be exploitable. 3: Prioritize the vulnerabilities that can be exploited remotely as they pose a higher risk. Once prioritized, apply patches or updates to fix the vulnerabilities. If patches are not immediately available, consider implementing temporary workarounds or mitigations to reduce the risk until a patch is released.
