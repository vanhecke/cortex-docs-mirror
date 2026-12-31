# Remote code execution risk due to publicly exposed and vulnerable GCP Cloud Function [Apache, CVE-2022-42889]
Sev: Critical
Type: Detection
Cat: POSTURE
Module: CSPM
Assets: GOOGLE_CLOUD_FUNCTION
Clouds: GCP
FID: 60001237
FType: Remote code execution risk due to publicly exposed and vulnerable GCP Cloud Function [Apache, CVE-2022-42889]
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/remote-code-execution-risk-due-to-publicly-exposed-and-vulnerable-gcp-cloud-function-apache

## Description

Publicly exposed GCP Cloud Functions vulnerable to Apache CVE-2022-42889 pose a significant remote code execution risk. Attackers can exploit this vulnerability to execute arbitrary code, potentially leading to data breaches and system compromise. An attacker could leverage the publicly accessible nature of the Cloud Function to send malicious requests exploiting the CVE-2022-42889 vulnerability. Successful exploitation grants the attacker complete control over the function's execution environment. Mitigation involves immediately patching the affected Cloud Functions with the latest version of Apache, removing the public exposure by configuring appropriate IAM roles and network restrictions, and implementing robust input validation to prevent future exploitation. This ensures only authorized users and applications can access the function. To prevent future occurrences, regularly update Apache components, enforce least privilege 'access_level' permissions, and implement automated vulnerability scanning and patching processes. Immediately review and restrict network access to the Cloud Function.

## Remediation

[PUBLIC_ACCESS] It is recommended to review and add appropriate, but restrictive roles before revoking access. To revoke access from 'allusers'/'allAuthenticatedUsers', follow the below mentioned steps: Login to GCP console Navigate to service 'Cloud Functions' Click on the function on which the alert is generated Go to tab 'PERMISSIONS' Review the roles to see if 'allusers'/'allAuthenticatedUsers' is present Click on the delete icon to revoke access from 'allusers'/'allAuthenticatedUsers' On Pop-up select the check box to confirm Click on 'REMOVE' [VULNERABILITY] Identify and access the reported resource affected by CVE-2022-42889 Perform thorough backups of software configurations and data before applying updates Refer below given URL to obtain more details on the vulnerability and fix https://nvd.nist.gov/vuln/detail/CVE-2022-42889
