# Authorization bypass risk due to a publicly exposed Azure Virtual Machine with an unauthorized Docker API access vulnerability (Docker, CVE-2024-41110)
Sev: Critical
Type: Detection
Cat: POSTURE
Module: CSPM
Assets: AZURE_VIRTUAL_MACHINE
Clouds: AZURE
FID: 60001448
FType: Authorization bypass risk due to a publicly exposed Azure Virtual Machine with an unauthorized Docker API access vulnerability (Docker, CVE-2024-41110)
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/authorization-bypass-risk-due-to-a-publicly-exposed-azure-virtual-machine-with-an-unauthorized

## Description

Publicly exposed Azure Virtual Machines with unauthorized Docker API access (CVE-2024-41110) pose a significant authorization bypass risk, enabling attackers to execute arbitrary commands and escalate privileges. Attackers can exploit CVE-2024-41110 by sending specially crafted API requests to a publicly accessible Docker daemon. Successful exploitation bypasses authentication and authorization mechanisms, granting attackers control over the VM and potentially the entire Azure environment. This risk is amplified by the VM's public exposure, eliminating the need for initial network penetration. Mitigation involves immediately patching the Docker Engine to a version not affected by CVE-2024-41110. Restricting network access to the Docker daemon to only trusted internal IPs is crucial. Regular security scanning and vulnerability management are vital for early detection of similar issues. To prevent future occurrences, enforce least privilege access, regularly update Docker, and implement robust network security controls. Immediately patch the affected VMs and restrict public access.

## Remediation

[INTERNET_EXPOSURE] Restrict Internet exposure of reported Virtual machines based on your business requirement by modifying Network security group rules to the trusted IP address To modify Network security group rules, Sign in to Azure Portal Select 'All services' Select 'Virtual Machines' under Compute Identify the Virtual machine that you want to restrict access to Internet Under 'Settings' click on 'Networking' In 'Inbound port rules' section, select the rule that allow Internet access (0.0.0.0/0) to the trusted IP address Refer following link for detailed steps to modify Network security group rules, https://learn.microsoft.com/en-us/azure/virtual-network/manage-network-security-group?tabs=network-security-group-portal#change-a-security-rule NOTE: When modifying Network security group rules, make sure that you don't lock yourself out of the instances. Always have a rule that allows you to access them for management purposes. [VULNERABILITY] Identify and access the reported resource affected by CVE-2024-41110 Perform thorough backups of software configurations and data before applying updates Refer to given URL to obtain more details on the vulnerability and fix https://nvd.nist.gov/vuln/detail/CVE-2024-41110
