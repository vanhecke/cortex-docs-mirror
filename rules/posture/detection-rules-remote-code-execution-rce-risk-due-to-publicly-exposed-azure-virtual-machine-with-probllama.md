# Remote Code Execution (RCE) risk due to publicly exposed Azure Virtual Machine with Probllama vulnerability (Ollama, CVE-2024-37032)
Sev: Critical
Type: Detection
Cat: POSTURE
Module: CSPM
Assets: AZURE_VIRTUAL_MACHINE
Clouds: AZURE
FID: 60001408
FType: Remote Code Execution (RCE) risk due to publicly exposed Azure Virtual Machine with Probllama vulnerability (Ollama, CVE-2024-37032)
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/remote-code-execution-rce-risk-due-to-publicly-exposed-azure-virtual-machine-with-probllama

## Description

Publicly accessible Azure Virtual Machines (VMs) with the Ollama vulnerability (CVE-2024-37032) allow attackers to execute arbitrary code, compromising the VM and potentially the entire network. Attackers can exploit the path traversal flaw in Ollama's file upload functionality to upload malicious files and execute arbitrary code. This risk is amplified by the VM's public exposure, making it easily accessible to malicious actors. The attack involves exploiting CVE-2024-37032 via a malicious file upload. Successful exploitation grants the attacker 'write' and 'execute' permissions, leading to complete system compromise. This compromise could allow data exfiltration, lateral movement within the network, and further malicious activities. The public accessibility of the VM significantly increases the likelihood of successful exploitation. Mitigation involves immediately patching the Ollama application to address CVE-2024-37032. Restricting network access to the VM by removing public facing endpoints or implementing appropriate Network Security Groups rules is crucial. Regular vulnerability scanning and patching are essential best practices to prevent future vulnerabilities. To prevent future occurrences, enforce a robust patching schedule for all software components. Implement strong network segmentation, using NSGs to limit VM access only to necessary networks. Regular security assessments and penetration testing can identify and address potential weaknesses before exploitation.

## Remediation

[Internet Exposure] Restrict Internet exposure of reported Virtual machines based on your business requirements by modifying Network security group rules to the trusted IP address. To modify Network security group rules, Sign in to the Azure Portal Select 'All services' Select 'Virtual Machines' under Compute Identify the Virtual machine that you want to restrict access to the Internet Under 'Settings' click on 'Networking' In the 'Inbound port rules' section, select the rule that allows Internet access (0.0.0.0/0) to the trusted IP address Refer following link for detailed steps to modify Network security group rules, https://learn.microsoft.com/en-us/azure/virtual-network/manage-network-security-group?tabs=network-security-group-portal#change-a-security-rule NOTE: When modifying Network security group rules, ensure you don't lock yourself out of the instances. Always have a rule that allows you to access them for management purposes. [VULNERABILITY] Identify and access the reported resource affected by CVE-2024-37032 Perform thorough backups of software configurations and data before applying updates Refer to given URL to obtain more details on the vulnerability and fix https://nvd.nist.gov/vuln/detail/CVE-2024-37032
