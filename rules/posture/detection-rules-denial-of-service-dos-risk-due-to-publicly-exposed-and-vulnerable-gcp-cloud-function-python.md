# Denial of Service (DoS) risk due to publicly exposed and vulnerable GCP Cloud Function [Python, CVE-2021-20270]
Sev: High
Type: Detection
Cat: POSTURE
Module: CSPM
Assets: GOOGLE_CLOUD_FUNCTION
Clouds: GCP
FID: 60001203
FType: Denial of Service (DoS) risk due to publicly exposed and vulnerable GCP Cloud Function [Python, CVE-2021-20270]
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/denial-of-service-dos-risk-due-to-publicly-exposed-and-vulnerable-gcp-cloud-function-python

## Description

Publicly exposed GCP Cloud Functions written in Python and vulnerable to CVE-2021-20270 pose a significant Denial of Service (DoS) risk. Attackers can exploit this vulnerability to render the function unavailable, impacting service availability. Malicious actors could leverage the public exposure to send crafted requests exploiting the CVE-2021-20270 vulnerability. This could lead to resource exhaustion and a denial-of-service condition, disrupting application functionality and potentially impacting business operations. Mitigation involves patching the vulnerability by updating the Cloud Function's runtime environment to a version that addresses CVE-2021-20270. Restricting network access to the Cloud Function, using 'setIamPolicy' to grant only necessary permissions, is crucial to prevent unauthorized access. Immediately patch the Cloud Function to address CVE-2021-20270. Restrict access to the function by configuring appropriate IAM roles and network firewall rules, limiting access to authorized internal networks only.

## Remediation

[PUBLIC_ACCESS] It is recommended to review and add appropriate, but restrictive roles before revoking access. To revoke access from 'allusers'/'allAuthenticatedUsers', follow the below mentioned steps: Login to GCP console Navigate to service 'Cloud Functions' Click on the function on which the alert is generated Go to tab 'PERMISSIONS' Review the roles to see if 'allusers'/'allAuthenticatedUsers' is present Click on the delete icon to revoke access from 'allusers'/'allAuthenticatedUsers' On Pop-up select the check box to confirm Click on 'REMOVE' [VULNERABILITY] Identify and access the reported resource affected by CVE-2021-20270 Perform thorough backups of software configurations and data before applying updates Refer below given URL to obtain more details on the vulnerability and fix https://nvd.nist.gov/vuln/detail/CVE-2021-20270
