# Remote Code Execution (RCE) risk due to publicly exposed and vulnerable Azure Function [Node.js, CVE-2021-21315]
Sev: High
Type: Detection
Cat: POSTURE
Module: CSPM
Assets: AZURE_APP_SERVICE
Clouds: AZURE
FID: 60001208
FType: Remote Code Execution (RCE) risk due to publicly exposed and vulnerable Azure Function [Node.js, CVE-2021-21315]
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/remote-code-execution-rce-risk-due-to-publicly-exposed-and-vulnerable-azure-function-node-js

## Description

Publicly accessible Azure Functions using vulnerable Node.js (CVE-2021-21315) create a significant Remote Code Execution (RCE) risk. Attackers can exploit this vulnerability to execute arbitrary commands on the underlying system. Attackers may leverage the public exposure of the Azure Function to inject malicious commands through vulnerable parameters. Successful exploitation grants the attacker complete control over the function's host, potentially leading to data breaches, system compromise, and further lateral movement within the cloud environment. Mitigation involves immediately patching the Node.js vulnerability (CVE-2021-21315) in the affected Azure Function. Restricting network access to the function, using appropriate authentication and authorization mechanisms, and implementing robust input validation are crucial best practices to prevent future exploitation. To prevent future occurrences, enforce least privilege 'access control' policies, regularly scan for vulnerabilities, and promptly apply security updates. Immediately remediate the identified vulnerability and restrict public access to the Azure Function.

## Remediation

[PUBLIC_ACCESS] Log in to the Azure portal Navigate to Function App Click on the reported Function App Under Settings section, Click on 'Networking' On the Networking page, under Inbound traffic configuration, select the Public network access setting. On the Access Restrictions page, review and remove the list of access restriction rules that are defined overly permissive for your app. To add an access restriction rule to your app, on the Access Restrictions page, select Add. The rule is only effective after saving. [VULNERABILITY] Identify and access the reported resource affected by CVE-2021-21315 Perform thorough backups of software configurations and data before applying updates Refer below given URL to obtain more details on the vulnerability and fix https://nvd.nist.gov/vuln/detail/CVE-2021-21315
