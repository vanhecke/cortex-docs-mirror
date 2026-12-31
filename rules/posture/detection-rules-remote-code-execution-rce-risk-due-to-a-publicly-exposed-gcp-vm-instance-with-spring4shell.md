# Remote code execution (RCE) risk due to a publicly exposed GCP VM instance with Spring4Shell vulnerability
Sev: Critical
Type: Detection
Cat: POSTURE
Module: CSPM
Assets: GOOGLE_COMPUTE_ENGINE_VM_INSTANCE
Clouds: GCP
FID: 60001032
FType: Remote code execution (RCE) risk due to a publicly exposed GCP VM instance with Spring4Shell vulnerability
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/remote-code-execution-rce-risk-due-to-a-publicly-exposed-gcp-vm-instance-with-spring4shell

## Description

Publicly exposed GCP VM instances with the Spring4Shell vulnerability pose a significant remote code execution (RCE) risk. Attackers can exploit this vulnerability to gain unauthorized access and control of the affected system. Exploitation involves attackers leveraging the Spring4Shell vulnerability through a publicly accessible web application running on the VM. Successful exploitation grants attackers complete control, potentially leading to data breaches, system compromise, and service disruption. The public exposure significantly increases the likelihood of successful attacks. Mitigation involves immediately patching the Spring4Shell vulnerability in the affected applications. This includes updating the Spring Framework to a version that addresses the vulnerability and implementing robust input validation to prevent similar future exploits. Regular security scanning and vulnerability management practices are crucial. To prevent future occurrences, restrict public access to GCP VM instances whenever possible. Implement strong network segmentation, regularly update software, and enforce least privilege access control. Immediately patch the identified vulnerability and review all exposed web applications.

## Remediation

[INTERNET_EXPOSURE] Restrict access to GCP VM instance by modifying VPC Firewall rules Log in to the GCP console Navigate to the Compute Engine dashboard Identify the reported VM instance that you want to restrict public access Under 'Network interfaces' section, click on the resource mentioned under 'Network' In 'VPC network details' page, go to 'FIREWALLS' tab Click on the firewall rules that allow unrestricted access (0.0.0.0/0) Select 'EDIT' under 'Source IPv4 ranges' remove (0.0.0.0/0) and add to the trusted IP address Click 'Save rules' to apply the changes [VULNERABILITY] Identify and access the reported resource affected by CVE-2022-22963 Perform thorough backups of software configurations and data before applying updates Refer below given URL to obtain more details on the vulnerability and fix https://nvd.nist.gov/vuln/detail/CVE-2022-22963 https://nvd.nist.gov/vuln/detail/CVE-2022-22965
