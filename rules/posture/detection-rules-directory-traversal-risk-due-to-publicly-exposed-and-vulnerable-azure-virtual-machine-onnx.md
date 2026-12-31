# Directory Traversal risk due to publicly exposed and vulnerable Azure Virtual Machine (ONNX, CVE-2024-27318, CVE-2022-25882)
Sev: Critical
Type: Detection
Cat: POSTURE
Module: CSPM
Assets: AZURE_VIRTUAL_MACHINE
Clouds: AZURE
FID: 60001359
FType: Directory Traversal risk due to publicly exposed and vulnerable Azure Virtual Machine (ONNX, CVE-2024-27318, CVE-2022-25882)
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/directory-traversal-risk-due-to-publicly-exposed-and-vulnerable-azure-virtual-machine-onnx

## Description

Publicly exposed Azure Virtual Machines with ONNX vulnerabilities (CVE-2024-27318, CVE-2022-25882) risk unauthorized file access and system compromise. Attackers can exploit directory traversal flaws in publicly accessible Azure VMs running vulnerable ONNX versions. Successful exploitation allows unauthorized access to sensitive files, potentially leading to data breaches and system control. The combination of public exposure and vulnerability significantly increases the attack surface. Mitigate this risk by immediately patching the vulnerable ONNX instances to the latest version. Ensure all network security groups properly restrict inbound access to the VMs, only allowing necessary traffic. Regularly scan for vulnerabilities and promptly address any discovered issues. Restrict public access to the Azure VMs. Update ONNX to a secure version. Implement robust input validation and secure coding practices to prevent future vulnerabilities. Regularly review and update network security rules.

## Remediation

[Internet Exposure] Restrict Internet exposure of reported Virtual machines based on your business requirement by modifying Network security group rules to the trusted IP address To modify Network security group rules, Sign in to Azure Portal Select 'All services' Select 'Virtual Machines' under Compute Identify the Virtual machine that you want to restrict access to Internet Under 'Settings' click on 'Networking' In 'Inbound port rules' section, select the rule that allow Internet access (0.0.0.0/0) to the trusted IP address Refer following link for detailed steps to modify Network security group rules, https://learn.microsoft.com/en-us/azure/virtual-network/manage-network-security-group?tabs=network-security-group-portal#change-a-security-rule NOTE: When modifying Network security group rules, make sure that you don't lock yourself out of the instances. Always have a rule that allows you to access them for management purposes. [Vulnerability] To patch or update the vulnerable software refer to https://nvd.nist.gov/vuln/detail/CVE-2024-27318 https://nvd.nist.gov/vuln/detail/CVE-2022-25882
