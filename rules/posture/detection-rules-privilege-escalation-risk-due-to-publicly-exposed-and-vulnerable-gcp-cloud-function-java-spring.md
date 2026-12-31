# Privilege escalation risk due to publicly exposed and vulnerable GCP Cloud Function [Java Spring Framework, CVE-2021-22118]
Sev: High
Type: Detection
Cat: POSTURE
Module: CSPM
Assets: GOOGLE_CLOUD_FUNCTION
Clouds: GCP
FID: 60001232
FType: Privilege escalation risk due to publicly exposed and vulnerable GCP Cloud Function [Java Spring Framework, CVE-2021-22118]
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/privilege-escalation-risk-due-to-publicly-exposed-and-vulnerable-gcp-cloud-function-java-spring

## Description

Publicly exposed GCP Cloud Functions utilizing the vulnerable Java Spring Framework (CVE-2021-22118) pose a significant privilege escalation risk. Attackers can exploit this vulnerability to gain unauthorized elevated access within the GCP environment. An attacker could leverage the public exposure to directly access the vulnerable Cloud Function. Successful exploitation of CVE-2021-22118 grants the attacker elevated privileges, potentially leading to data breaches, system compromise, or complete control of the affected GCP resources. Mitigation involves promptly patching the Java Spring Framework within the Cloud Function to address CVE-2021-22118. Restricting network access to the Cloud Function, ensuring only authorized internal networks or IP addresses can connect, is crucial. Implementing robust authentication and authorization mechanisms further minimizes the risk. Immediately patch the vulnerable Java Spring Framework. Restrict network access to the Cloud Function, using appropriate IAM roles and network configurations. Regularly scan for and address vulnerabilities to maintain a secure environment.

## Remediation

[PUBLIC_ACCESS] It is recommended to review and add appropriate, but restrictive roles before revoking access. To revoke access from 'allusers'/'allAuthenticatedUsers', follow the below mentioned steps: Login to GCP console Navigate to service 'Cloud Functions' Click on the function on which the alert is generated Go to tab 'PERMISSIONS' Review the roles to see if 'allusers'/'allAuthenticatedUsers' is present Click on the delete icon to revoke access from 'allusers'/'allAuthenticatedUsers' On Pop-up select the check box to confirm Click on 'REMOVE' [VULNERABILITY] Identify and access the reported resource affected by CVE-2021-22118 Perform thorough backups of software configurations and data before applying updates Refer below given URL to obtain more details on the vulnerability and fix https://nvd.nist.gov/vuln/detail/CVE-2021-22118
