# Denial of Service (DoS) risk due to publicly exposed and vulnerable GCP VM instance [Java Spring Framework, CVE-2021-22119]
Sev: High
Type: Detection
Cat: POSTURE
Module: CSPM
Assets: GOOGLE_COMPUTE_ENGINE_VM_INSTANCE
Clouds: GCP
FID: 60001236
FType: Denial of Service (DoS) risk due to publicly exposed and vulnerable GCP VM instance [Java Spring Framework, CVE-2021-22119]
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/denial-of-service-dos-risk-due-to-publicly-exposed-and-vulnerable-gcp-vm-instance-java-spring

## Description

Publicly exposed GCP virtual machines (VMs) with the Java Spring Framework vulnerability (CVE-2021-22119) risk denial-of-service (DoS) attacks. Exploiting this vulnerability can render the VM unavailable. Attackers can scan for publicly accessible VMs with this known vulnerability. Successful exploitation leads to a DoS condition, disrupting services and impacting business operations. The public exposure significantly increases the attack surface. Mitigation involves patching the Java Spring Framework to address CVE-2021-22119. Ensure the VM's firewall rules restrict inbound traffic to only necessary ports. Regular vulnerability scanning and patching are crucial security best practices. Immediately patch the vulnerable VMs and restrict public access. Configure appropriate firewall rules. Implement a robust vulnerability management program for continuous monitoring and remediation.

## Remediation

[INTERNET_EXPOSURE] Restrict access to GCP VM instance by modifying VPC Firewall rules Log in to the GCP console Navigate to the Compute Engine dashboard Identify the reported VM instance that you want to restrict public access Under 'Network interfaces' section, click on the resource mentioned under 'Network' In 'VPC network details' page, go to 'FIREWALLS' tab Click on the firewall rules that allow unrestricted access (0.0.0.0/0) Select 'EDIT' under 'Source IPv4 ranges' remove (0.0.0.0/0) and add to the trusted IP address Click 'Save rules' to apply the changes [VULNERABILITY] Identify and access the reported resource affected by CVE-2021-22119 Perform thorough backups of software configurations and data before applying updates Refer below given URL to obtain more details on the vulnerability and fix https://nvd.nist.gov/vuln/detail/CVE-2021-22119
