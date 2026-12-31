# Command injection risk due to publicly exposed and vulnerable GCP VM instance (Atlassian Bitbucket Server and Data Center, CVE-2022-36804)
Sev: Critical
Type: Detection
Cat: POSTURE
Module: CSPM
Assets: GOOGLE_COMPUTE_ENGINE_VM_INSTANCE
Clouds: GCP
FID: 60001320
FType: Command injection risk due to publicly exposed and vulnerable GCP VM instance (Atlassian Bitbucket Server and Data Center, CVE-2022-36804)
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/command-injection-risk-due-to-publicly-exposed-and-vulnerable-gcp-vm-instance-atlassian

## Description

Publicly exposed GCP Virtual Machines running Atlassian Bitbucket Server and Data Center with the CVE-2022-36804 command injection vulnerability pose a significant security risk. Attackers could exploit this attack path by sending malicious commands to the publicly accessible Bitbucket instance. Successful exploitation allows arbitrary command execution on the host operating system, potentially leading to complete system compromise, data breaches, and privilege escalation. This exposes sensitive data and could disrupt operations. Mitigate this risk by immediately patching the Atlassian Bitbucket Server and Data Center instances to address CVE-2022-36804. Apply appropriate access controls, restricting public access to only necessary ports and services. Regular vulnerability scanning and patching are crucial for proactive security. To prevent future occurrences, implement a robust security posture. Regularly scan for vulnerabilities, enforce least privilege, and restrict public access. Immediately patch identified vulnerabilities and use a firewall to control network access.

## Remediation

[INTERNET_EXPOSURE] Restrict access to GCP VM instance by modifying VPC Firewall rules Log in to the GCP console Navigate to the Compute Engine dashboard Identify the reported VM instance that you want to restrict public access Under 'Network interfaces' section, click on the resource mentioned under 'Network' In 'VPC network details' page, go to 'FIREWALLS' tab Click on the firewall rules that allow unrestricted access (0.0.0.0/0) Select 'EDIT' under 'Source IPv4 ranges' remove (0.0.0.0/0) and add to the trusted IP address Click 'Save rules' to apply the changes [VULNERABILITY] Identify and access the reported resource affected by CVE-2022-36804 Perform thorough backups of software configurations and data before applying updates Refer below given URL to obtain more details on the vulnerability and fix https://nvd.nist.gov/vuln/detail/CVE-2022-36804
