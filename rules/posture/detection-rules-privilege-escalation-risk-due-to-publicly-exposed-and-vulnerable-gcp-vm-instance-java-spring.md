# Privilege escalation risk due to publicly exposed and vulnerable GCP VM instance [Java Spring Framework, CVE-2021-22118]
Sev: High
Type: Detection
Cat: POSTURE
Module: CSPM
Assets: GOOGLE_COMPUTE_ENGINE_VM_INSTANCE
Clouds: GCP
FID: 60001221
FType: Privilege escalation risk due to publicly exposed and vulnerable GCP VM instance [Java Spring Framework, CVE-2021-22118]
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/privilege-escalation-risk-due-to-publicly-exposed-and-vulnerable-gcp-vm-instance-java-spring

## Description

Publicly exposed Google Cloud Platform (GCP) virtual machine (VM) instances running vulnerable Java Spring Framework applications (CVE-2021-22118) pose a significant privilege escalation risk. Attackers can exploit this vulnerability to gain unauthorized access and control of the system. Exploitation involves leveraging the CVE-2021-22118 vulnerability in the Java Spring Framework to escalate privileges on the publicly accessible VM. This allows attackers to execute arbitrary code, potentially leading to data breaches, system compromise, and further lateral movement within the GCP environment. Mitigation involves immediately patching the vulnerable Java Spring Framework application to address CVE-2021-22118. Furthermore, ensure the VM instance is not publicly accessible by restricting network access using firewall rules or Virtual Private Cloud (VPC) networking. These steps limit exposure and prevent unauthorized access attempts. To prevent future occurrences, implement robust security practices. Regularly update software, employ strong access controls, and utilize security tools to detect and prevent vulnerabilities. Immediately review and restrict 'network-interfaces' permissions to prevent public exposure.

## Remediation

[INTERNET_EXPOSURE] Restrict access to GCP VM instance by modifying VPC Firewall rules Log in to the GCP console Navigate to the Compute Engine dashboard Identify the reported VM instance that you want to restrict public access Under 'Network interfaces' section, click on the resource mentioned under 'Network' In 'VPC network details' page, go to 'FIREWALLS' tab Click on the firewall rules that allow unrestricted access (0.0.0.0/0) Select 'EDIT' under 'Source IPv4 ranges' remove (0.0.0.0/0) and add to the trusted IP address Click 'Save rules' to apply the changes [VULNERABILITY] Identify and access the reported resource affected by CVE-2021-22118 Perform thorough backups of software configurations and data before applying updates Refer below given URL to obtain more details on the vulnerability and fix https://nvd.nist.gov/vuln/detail/CVE-2021-22118
