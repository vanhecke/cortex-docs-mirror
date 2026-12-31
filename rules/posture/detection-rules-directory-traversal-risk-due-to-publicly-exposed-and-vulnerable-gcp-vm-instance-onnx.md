# Directory Traversal risk due to publicly exposed and vulnerable GCP VM instance (ONNX, CVE-2024-27318, CVE-2022-25882)
Sev: High
Type: Detection
Cat: POSTURE
Module: CSPM
Assets: GOOGLE_COMPUTE_ENGINE_VM_INSTANCE
Clouds: GCP
FID: 60001360
FType: Directory Traversal risk due to publicly exposed and vulnerable GCP VM instance (ONNX, CVE-2024-27318, CVE-2022-25882)
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/directory-traversal-risk-due-to-publicly-exposed-and-vulnerable-gcp-vm-instance-onnx

## Description

Publicly exposed GCP VM instances with ONNX vulnerabilities (CVE-2024-27318, CVE-2022-25882) risk unauthorized file access and system compromise. Attackers can exploit directory traversal flaws in ONNX, bypassing security measures to access sensitive data or execute malicious code. This is exacerbated by the public exposure, making the VMs readily exploitable. Attackers may leverage publicly accessible network services on these VMs to send crafted requests exploiting the 'external_data' field in ONNX's tensor proto. Successful exploitation allows reading arbitrary files, potentially revealing sensitive information or enabling further attacks. This compromises confidentiality and integrity. Mitigation involves immediately patching vulnerable ONNX versions to address the directory traversal flaws. Ensure all ONNX instances are updated to versions that incorporate the necessary security fixes. Regular vulnerability scanning and patching are crucial for maintaining a secure environment. To prevent exploitation, restrict network access to the VMs. Only allow necessary inbound traffic through firewalls. Implement robust input validation to prevent directory traversal attempts within the application itself. Immediately patch all vulnerable ONNX instances.

## Remediation

[Internet Exposure] Restrict Internet exposure of reported VM instance based on your business requirement by modifying VPC firewall rules to the trusted IP address, To modify VPC firewall rules, Login to GCP Console Go to 'VM instance' Identify the VM instance that you want to restrict access to Internet Update VPC firewall rule that allow Internet access (0.0.0.0/0) to trusted IP address Refer following links for detailed steps to modify VPC firewall rules, To list VPC firewall rules for a network interface of a VM instance https://cloud.google.com/firewall/docs/using-firewalls#listing-rules-vm To Update VPC firewall rules https://cloud.google.com/firewall/docs/using-firewalls#updating_firewall_rules NOTE: When modifying Network security group rules, make sure that you don't lock yourself out of the instances. Always have a rule that allows you to access them for management purposes. [Vulnerability] To patch or update the vulnerable software refer to https://nvd.nist.gov/vuln/detail/CVE-2024-27318 https://nvd.nist.gov/vuln/detail/CVE-2022-25882
