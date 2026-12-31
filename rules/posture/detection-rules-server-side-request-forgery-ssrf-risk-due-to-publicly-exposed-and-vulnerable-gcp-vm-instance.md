# Server Side Request Forgery (SSRF) risk due to publicly exposed and vulnerable GCP VM instance [Node.js, CVE-2020-28168]
Sev: High
Type: Detection
Cat: POSTURE
Module: CSPM
Assets: GOOGLE_COMPUTE_ENGINE_VM_INSTANCE
Clouds: GCP
FID: 60001197
FType: Server Side Request Forgery (SSRF) risk due to publicly exposed and vulnerable GCP VM instance [Node.js, CVE-2020-28168]
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/server-side-request-forgery-ssrf-risk-due-to-publicly-exposed-and-vulnerable-gcp-vm-instance

## Description

Publicly accessible GCP VM instances running vulnerable Node.js applications (CVE-2020-28168) risk exploitation via Server-Side Request Forgery (SSRF). Attackers can leverage this vulnerability to make unauthorized HTTP requests from the compromised server. Exploitation occurs when an attacker sends a crafted request to the vulnerable application. The application then forwards this request to a target specified by the attacker, potentially accessing internal systems or exfiltrating sensitive data. This poses a significant risk of data breaches and unauthorized access to internal resources. Mitigation involves patching the vulnerable Node.js application to address CVE-2020-28168. Additionally, ensure the GCP VM instance is not publicly accessible; restrict access using firewall rules, allowing only necessary traffic. This minimizes the attack surface and prevents direct access to the vulnerable application. Immediately patch the Node.js application. Restrict network access to the GCP VM instance via firewall rules, only permitting trusted IP addresses and ports. Regularly scan for vulnerabilities and maintain updated software.

## Remediation

[INTERNET_EXPOSURE] Restrict access to GCP VM instance by modifying VPC Firewall rules Log in to the GCP console Navigate to the Compute Engine dashboard Identify the reported VM instance that you want to restrict public access Under 'Network interfaces' section, click on the resource mentioned under 'Network' In 'VPC network details' page, go to 'FIREWALLS' tab Click on the firewall rules that allow unrestricted access (0.0.0.0/0) Select 'EDIT' under 'Source IPv4 ranges' remove (0.0.0.0/0) and add to the trusted IP address Click 'Save rules' to apply the changes [VULNERABILITY] Identify and access the reported resource affected by CVE-2020-28168 Perform thorough backups of software configurations and data before applying updates Refer below given URL to obtain more details on the vulnerability and fix https://nvd.nist.gov/vuln/detail/CVE-2020-28168
