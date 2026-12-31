# CRLF Injection risk due to publicly exposed and vulnerable GCP Cloud Function [Python, CVE-2020-26137]
Sev: Medium
Type: Detection
Cat: POSTURE
Module: CSPM
Assets: GOOGLE_CLOUD_FUNCTION
Clouds: GCP
FID: 60001202
FType: CRLF Injection risk due to publicly exposed and vulnerable GCP Cloud Function [Python, CVE-2020-26137]
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/crlf-injection-risk-due-to-publicly-exposed-and-vulnerable-gcp-cloud-function-python

## Description

Publicly exposed GCP Cloud Functions written in Python with the CVE-2020-26137 vulnerability are susceptible to CRLF injection attacks. Attackers could exploit this attack path to manipulate HTTP headers and potentially redirect traffic or inject malicious code. This poses a significant risk of data breaches, session hijacking, and other compromises. Attackers can leverage the public exposure of the Cloud Function to send crafted requests containing CRLF sequences. Successful injection allows attackers to modify HTTP headers, potentially redirecting users to malicious websites or inserting malicious JavaScript into responses. This can lead to data exfiltration, account takeover, or other serious security breaches. Mitigate this risk by immediately restricting access to the Cloud Function. Implement appropriate authentication and authorization mechanisms to limit access only to trusted sources. Updating the Cloud Function to the latest version that addresses CVE-2020-26137 is crucial for patching the vulnerability. To prevent future occurrences, enforce a strict policy requiring all Cloud Functions to have proper authentication and authorization configured. Regularly scan for vulnerabilities using automated tools and ensure that all dependencies are updated promptly. This proactive approach minimizes the attack surface and prevents similar exposures.

## Remediation

[PUBLIC_ACCESS] It is recommended to review and add appropriate, but restrictive roles before revoking access. To revoke access from 'allusers'/'allAuthenticatedUsers', follow the below mentioned steps: Login to GCP console Navigate to service 'Cloud Functions' Click on the function on which the alert is generated Go to tab 'PERMISSIONS' Review the roles to see if 'allusers'/'allAuthenticatedUsers' is present Click on the delete icon to revoke access from 'allusers'/'allAuthenticatedUsers' On Pop-up select the check box to confirm Click on 'REMOVE' [VULNERABILITY] Identify and access the reported resource affected by CVE-2020-26137 Perform thorough backups of software configurations and data before applying updates Refer below given URL to obtain more details on the vulnerability and fix https://nvd.nist.gov/vuln/detail/CVE-2020-26137
