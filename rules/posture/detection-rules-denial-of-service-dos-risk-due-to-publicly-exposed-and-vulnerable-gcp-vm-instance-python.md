# Denial of Service (DoS) risk due to publicly exposed and vulnerable GCP VM instance [Python, CVE-2021-20270]
Sev: High
Type: Detection
Cat: POSTURE
Module: CSPM
Assets: GOOGLE_COMPUTE_ENGINE_VM_INSTANCE
Clouds: GCP
FID: 60001199
FType: Denial of Service (DoS) risk due to publicly exposed and vulnerable GCP VM instance [Python, CVE-2021-20270]
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/denial-of-service-dos-risk-due-to-publicly-exposed-and-vulnerable-gcp-vm-instance-python

## Description

Publicly exposed GCP VM instances running vulnerable Python applications (CVE-2021-20270) pose a significant Denial of Service (DoS) risk. Attackers can exploit this vulnerability to render the affected VMs unavailable, disrupting services and impacting business operations. Attackers could leverage the publicly accessible nature of the VM and exploit the CVE-2021-20270 vulnerability in the Python application to launch a DoS attack. Successful exploitation could lead to service unavailability, impacting application performance and potentially causing significant business disruption. Mitigation involves immediately patching the vulnerable Python application to address CVE-2021-20270. Restricting network access to the VM instance, using 'setIamPolicy' to limit access to authorized users only, is crucial to prevent unauthorized access. Regular security patching and vulnerability scanning are essential best practices. To prevent future occurrences, enforce strict network access controls, regularly update software, and implement robust vulnerability management processes. Immediately patch the vulnerable application and restrict public access to the VM using appropriate firewall rules and IAM permissions.

## Remediation

[INTERNET_EXPOSURE] Restrict access to GCP VM instance by modifying VPC Firewall rules Log in to the GCP console Navigate to the Compute Engine dashboard Identify the reported VM instance that you want to restrict public access Under 'Network interfaces' section, click on the resource mentioned under 'Network' In 'VPC network details' page, go to 'FIREWALLS' tab Click on the firewall rules that allow unrestricted access (0.0.0.0/0) Select 'EDIT' under 'Source IPv4 ranges' remove (0.0.0.0/0) and add to the trusted IP address Click 'Save rules' to apply the changes [VULNERABILITY] Identify and access the reported resource affected by CVE-2021-20270 Perform thorough backups of software configurations and data before applying updates Refer below given URL to obtain more details on the vulnerability and fix https://nvd.nist.gov/vuln/detail/CVE-2021-20270
