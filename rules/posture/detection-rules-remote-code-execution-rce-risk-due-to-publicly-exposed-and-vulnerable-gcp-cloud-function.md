# Remote Code Execution (RCE) risk due to publicly exposed and vulnerable GCP Cloud Function [Node.js, CVE-2021-21315]
Sev: High
Type: Detection
Cat: POSTURE
Module: CSPM
Assets: GOOGLE_CLOUD_FUNCTION
Clouds: GCP
FID: 60001200
FType: Remote Code Execution (RCE) risk due to publicly exposed and vulnerable GCP Cloud Function [Node.js, CVE-2021-21315]
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/remote-code-execution-rce-risk-due-to-publicly-exposed-and-vulnerable-gcp-cloud-function

## Description

Publicly exposed GCP Cloud Functions employing vulnerable Node.js (CVE-2021-21315) create a significant Remote Code Execution (RCE) risk. Attackers can exploit this vulnerability to execute arbitrary commands on the underlying system. Compromise occurs when an attacker leverages the publicly accessible function and injects malicious code into input parameters. Successful exploitation grants the attacker complete control, potentially leading to data breaches, system compromise, and further lateral movement within the cloud environment. Mitigation involves immediately patching the vulnerable Node.js version within the Cloud Function to address CVE-2021-21315. Restricting network access to the Cloud Function, only allowing trusted IP addresses or VPC service controls, is also crucial to prevent unauthorized access. To prevent future occurrences, enforce a rigorous patching schedule for all dependencies. Implement robust input validation and sanitization to prevent command injection vulnerabilities. Regularly review and audit permission grants to ensure only necessary access is provided.

## Remediation

[PUBLIC_ACCESS] It is recommended to review and add appropriate, but restrictive roles before revoking access. To revoke access from 'allusers'/'allAuthenticatedUsers', follow the below mentioned steps: Login to GCP console Navigate to service 'Cloud Functions' Click on the function on which the alert is generated Go to tab 'PERMISSIONS' Review the roles to see if 'allusers'/'allAuthenticatedUsers' is present Click on the delete icon to revoke access from 'allusers'/'allAuthenticatedUsers' On Pop-up select the check box to confirm Click on 'REMOVE' [VULNERABILITY] Identify and access the reported resource affected by CVE-2021-21315 Perform thorough backups of software configurations and data before applying updates Refer below given URL to obtain more details on the vulnerability and fix https://nvd.nist.gov/vuln/detail/CVE-2021-21315
