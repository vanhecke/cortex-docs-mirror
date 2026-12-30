# Sensitive data exposure risk due to publicly exposed and vulnerable Azure Virtual Machine (Argo CD, CVE-2022-24348)

ID: posture/detection-rules-sensitive-data-exposure-risk-due-to-publicly-exposed-and-vulnerable-azure-virtual-machine-argo
Severity: High
Type: Detection
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Publicly accessible Azure Virtual Machines (VMs) with the Argo CD vulnerability (CVE-2022-24348) risk sensitive data exposure. Exploiting this vulnerability could lead to unauthorized access of confidential information. Attackers can leverage the publicly exposed VM to exploit CVE-2022-24348 in Argo CD. Successful exploitation grants access to sensitive data like secrets and API keys, potentially leading to data breaches and reputational damage. Mitigation involves patching the Argo CD application to address CVE-2022-24348. Ensure the VM is not publicly accessible; restrict network access using Network Security Groups or similar mechanisms. Regular security scans and vulnerability management are crucial. Immediately patch the Argo CD application. Restrict network access to the VM, ensuring it's only accessible from authorized networks. Implement robust security monitoring to detect suspicious activity.

## Response

[INTERNET_EXPOSURE] Restrict access to Azure Virtual machine by modfying Inbound port rules Sign in to the Azure Portal using your Azure account credentials Navigate to the Virtual machine dashboard Identify the reported virtual machine that you want to restrict public access Navigate to the 'Networking' section Under 'Inbound port rules', click on inbound rules that have 'Source' having 'Any' or 'Internet' or IP addresses containing (0.0.0.0/0) Set the 'Source' to the 'IP addresses' and enter trusted IP address or CIDR range in 'Source IP addresses/CIDR ranges' Click 'Save' to apply the changes [VULNERABILITY] Identify and access the reported resource affected by CVE-2022-24348 Perform thorough backups of software configurations and data before applying updates Refer below given URL to obtain more details on the vulnerability and fix https://nvd.nist.gov/vuln/detail/CVE-2022-24348
