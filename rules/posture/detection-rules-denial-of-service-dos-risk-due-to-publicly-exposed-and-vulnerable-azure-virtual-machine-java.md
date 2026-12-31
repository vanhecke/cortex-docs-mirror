# Denial of Service (DoS) risk due to publicly exposed and vulnerable Azure Virtual Machine [Java Spring Framework, CVE-2021-22119]
Sev: High
Type: Detection
Cat: POSTURE
Module: CSPM
Assets: AZURE_VIRTUAL_MACHINE
Clouds: AZURE
FID: 60001235
FType: Denial of Service (DoS) risk due to publicly exposed and vulnerable Azure Virtual Machine [Java Spring Framework, CVE-2021-22119]
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/denial-of-service-dos-risk-due-to-publicly-exposed-and-vulnerable-azure-virtual-machine-java

## Description

Publicly exposed Azure Virtual Machines running vulnerable Java Spring Framework applications (CVE-2021-22119) risk denial-of-service attacks. Attackers can exploit this vulnerability to exhaust system resources, causing service disruptions. Malicious actors could leverage publicly accessible IP addresses to target the vulnerability. Successful exploitation leads to resource exhaustion, resulting in application unavailability and potential business disruption. This compromises the availability and potentially impacts confidentiality and integrity. Mitigate this risk by immediately patching the Java Spring Framework to address CVE-2021-22119. Restrict network access to the virtual machine using network security groups, allowing only necessary traffic. Regular vulnerability scanning and patching are crucial best practices. To prevent future occurrences, implement a robust patching schedule and regularly scan for vulnerabilities. Ensure only authorized traffic reaches the VM. Employ a strong security posture through least privilege access and regular security assessments.

## Remediation

[INTERNET_EXPOSURE] Restrict access to Azure Virtual machine by modfying Inbound port rules Sign in to the Azure Portal using your Azure account credentials Navigate to the Virtual machine dashboard Identify the reported virtual machine that you want to restrict public access Navigate to the 'Networking' section Under 'Inbound port rules', click on inbound rules that have 'Source' having 'Any' or 'Internet' or IP addresses containing (0.0.0.0/0) Set the 'Source' to the 'IP addresses' and enter trusted IP address or CIDR range in 'Source IP addresses/CIDR ranges' Click 'Save' to apply the changes [VULNERABILITY] Identify and access the reported resource affected by CVE-2021-22119 Perform thorough backups of software configurations and data before applying updates Refer below given URL to obtain more details on the vulnerability and fix https://nvd.nist.gov/vuln/detail/CVE-2021-22119
