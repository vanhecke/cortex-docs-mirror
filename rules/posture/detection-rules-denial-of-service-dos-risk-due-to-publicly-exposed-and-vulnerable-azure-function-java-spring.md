# Denial of Service (DoS) risk due to publicly exposed and vulnerable Azure Function [Java Spring Framework, CVE-2021-22119]
Sev: High
Type: Detection
Cat: POSTURE
Module: CSPM
Assets: AZURE_APP_SERVICE
Clouds: AZURE
FID: 60001226
FType: Denial of Service (DoS) risk due to publicly exposed and vulnerable Azure Function [Java Spring Framework, CVE-2021-22119]
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/denial-of-service-dos-risk-due-to-publicly-exposed-and-vulnerable-azure-function-java-spring

## Description

Publicly exposed Azure Functions utilizing the Java Spring Framework and vulnerable to CVE-2021-22119 present a significant Denial of Service (DoS) risk. Attackers can exploit this vulnerability to render the function unavailable, impacting service availability and potentially causing business disruption. Successful exploitation leverages the CVE-2021-22119 vulnerability within the Java Spring Framework, which allows attackers to trigger a denial-of-service condition. Public exposure of the Azure Function removes any network-based protection, making it easily accessible to malicious actors. This significantly increases the likelihood of a successful attack. Mitigation involves immediately patching the vulnerable Java Spring Framework within the Azure Function to address CVE-2021-22119. Restricting network access to the Azure Function, using appropriate network security groups, further reduces the attack surface and prevents unauthorized access. This layered approach ensures robust protection. To prevent future occurrences, regularly update the Java Spring Framework within all Azure Functions to the latest version. Implement a robust vulnerability management program to proactively identify and remediate potential security flaws. Regular security assessments and penetration testing are also crucial for maintaining a secure posture.

## Remediation

[PUBLIC_ACCESS] Log in to the Azure portal Navigate to Function App Click on the reported Function App Under Settings section, Click on 'Networking' On the Networking page, under Inbound traffic configuration, select the Public network access setting. On the Access Restrictions page, review and remove the list of access restriction rules that are defined overly permissive for your app. To add an access restriction rule to your app, on the Access Restrictions page, select Add. The rule is only effective after saving. [VULNERABILITY] Identify and access the reported resource affected by CVE-2021-22119 Perform thorough backups of software configurations and data before applying updates Refer below given URL to obtain more details on the vulnerability and fix https://nvd.nist.gov/vuln/detail/CVE-2021-22119
