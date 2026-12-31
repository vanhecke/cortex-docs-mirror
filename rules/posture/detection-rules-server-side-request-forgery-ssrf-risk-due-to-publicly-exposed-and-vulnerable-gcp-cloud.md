# Server Side Request Forgery (SSRF) risk due to publicly exposed and vulnerable GCP Cloud Function [Node.js, CVE-2020-28168]
Sev: High
Type: Detection
Cat: POSTURE
Module: CSPM
Assets: GOOGLE_CLOUD_FUNCTION
Clouds: GCP
FID: 60001201
FType: Server Side Request Forgery (SSRF) risk due to publicly exposed and vulnerable GCP Cloud Function [Node.js, CVE-2020-28168]
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/server-side-request-forgery-ssrf-risk-due-to-publicly-exposed-and-vulnerable-gcp-cloud

## Description

Publicly exposed GCP Cloud Functions utilizing Node.js and vulnerable to CVE-2020-28168 are susceptible to Server-Side Request Forgery (SSRF). This allows attackers to leverage the function to make HTTP requests to arbitrary domains, potentially accessing internal systems or exfiltrating sensitive data. Attackers can exploit this vulnerability by crafting malicious requests to the publicly accessible Cloud Function. Successful exploitation grants the attacker control over the server-side application's network access, enabling data breaches, internal network reconnaissance, and other harmful actions. The public exposure significantly increases the risk of successful exploitation. Mitigation involves updating the Node.js runtime environment to a version that addresses CVE-2020-28168. Restricting network access for the Cloud Function, using 'cloudfunctions.setIamPolicy' to limit the 'cloudfunctions.invoke' permission only to trusted services, is crucial to prevent unauthorized access. This best practice minimizes the attack surface. Immediately patch the Node.js vulnerability. Restrict the Cloud Function's network access and carefully manage IAM permissions. Regularly review and update dependencies to prevent future vulnerabilities and maintain a secure configuration.

## Remediation

[PUBLIC_ACCESS] It is recommended to review and add appropriate, but restrictive roles before revoking access. To revoke access from 'allusers'/'allAuthenticatedUsers', follow the below mentioned steps: Login to GCP console Navigate to service 'Cloud Functions' Click on the function on which the alert is generated Go to tab 'PERMISSIONS' Review the roles to see if 'allusers'/'allAuthenticatedUsers' is present Click on the delete icon to revoke access from 'allusers'/'allAuthenticatedUsers' On Pop-up select the check box to confirm Click on 'REMOVE' [VULNERABILITY] Identify and access the reported resource affected by CVE-2020-28168 Perform thorough backups of software configurations and data before applying updates Refer below given URL to obtain more details on the vulnerability and fix https://nvd.nist.gov/vuln/detail/CVE-2020-28168
