# Privilege escalation risk due to publicly exposed and vulnerable Azure Function [Java Spring Framework, CVE-2021-22118]
Sev: High
Type: Detection
Cat: POSTURE
Module: CSPM
Assets: AZURE_APP_SERVICE
Clouds: AZURE
FID: 60001224
FType: Privilege escalation risk due to publicly exposed and vulnerable Azure Function [Java Spring Framework, CVE-2021-22118]
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/privilege-escalation-risk-due-to-publicly-exposed-and-vulnerable-azure-function-java-spring

## Description

Publicly accessible Azure Functions utilizing the Java Spring Framework and vulnerable to CVE-2021-22118 present a significant privilege escalation risk. Unauthenticated attackers could exploit this vulnerability to gain elevated privileges within the Azure environment. Attackers can leverage this vulnerability by sending specifically crafted requests to the exposed function. Successful exploitation grants unauthorized access to system resources and potentially sensitive data, leading to data breaches, service disruptions, and further compromise of the cloud environment. Mitigate this risk by immediately patching the vulnerable Java Spring Framework within the Azure Function to address CVE-2021-22118. Restrict network access to the Azure Function, ensuring it's only accessible from authorized networks or via appropriate authentication mechanisms like 'Azure Active Directory'. To prevent future occurrences, implement a robust vulnerability management program and regularly scan for and remediate vulnerabilities. Enforce least privilege access and rigorously review and control network access policies for all Azure resources.

## Remediation

[PUBLIC_ACCESS] Log in to the Azure portal Navigate to Function App Click on the reported Function App Under Settings section, Click on 'Networking' On the Networking page, under Inbound traffic configuration, select the Public network access setting. On the Access Restrictions page, review and remove the list of access restriction rules that are defined overly permissive for your app. To add an access restriction rule to your app, on the Access Restrictions page, select Add. The rule is only effective after saving. [VULNERABILITY] Identify and access the reported resource affected by CVE-2021-22118 Perform thorough backups of software configurations and data before applying updates Refer below given URL to obtain more details on the vulnerability and fix https://nvd.nist.gov/vuln/detail/CVE-2021-22118
