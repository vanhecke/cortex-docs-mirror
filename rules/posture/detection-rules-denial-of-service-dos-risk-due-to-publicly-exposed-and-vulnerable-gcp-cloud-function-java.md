# Denial of Service (DoS) risk due to publicly exposed and vulnerable GCP Cloud Function [Java Spring Framework, CVE-2021-22119]
Sev: High
Type: Detection
Cat: POSTURE
Module: CSPM
Assets: GOOGLE_CLOUD_FUNCTION
Clouds: GCP
FID: 60001233
FType: Denial of Service (DoS) risk due to publicly exposed and vulnerable GCP Cloud Function [Java Spring Framework, CVE-2021-22119]
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/denial-of-service-dos-risk-due-to-publicly-exposed-and-vulnerable-gcp-cloud-function-java

## Description

Publicly exposed GCP Cloud Functions utilizing the vulnerable Java Spring Framework (CVE-2021-22119) pose a significant Denial of Service (DoS) risk. Attackers can exploit this vulnerability to exhaust resources, rendering the function unavailable. Malicious actors could leverage the public exposure to send crafted requests exploiting CVE-2021-22119. Successful exploitation leads to resource exhaustion, causing a DoS condition and impacting application availability and potentially impacting dependent services. Mitigate this risk by immediately patching the Java Spring Framework to address CVE-2021-22119. Restrict access to the Cloud Function, ensuring it's only accessible via private networks or authorized services using 'cloudfunctions.invoke'. This minimizes the attack surface. Restrict network access to the Cloud Function, patch the vulnerability, and regularly update dependencies. Prioritize patching and implement network segmentation for improved security posture.

## Remediation

[PUBLIC_ACCESS] It is recommended to review and add appropriate, but restrictive roles before revoking access. To revoke access from 'allusers'/'allAuthenticatedUsers', follow the below mentioned steps: Login to GCP console Navigate to service 'Cloud Functions' Click on the function on which the alert is generated Go to tab 'PERMISSIONS' Review the roles to see if 'allusers'/'allAuthenticatedUsers' is present Click on the delete icon to revoke access from 'allusers'/'allAuthenticatedUsers' On Pop-up select the check box to confirm Click on 'REMOVE' [VULNERABILITY] Identify and access the reported resource affected by CVE-2021-22119 Perform thorough backups of software configurations and data before applying updates Refer below given URL to obtain more details on the vulnerability and fix https://nvd.nist.gov/vuln/detail/CVE-2021-22119
