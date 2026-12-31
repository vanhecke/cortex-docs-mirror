# Privilege escalation and lateral movement risk due to a publicly exposed and vulnerable GCP Cloud Function with primitive basic role assigned
Sev: Critical
Type: Detection
Cat: POSTURE
Module: CSPM
Assets: GOOGLE_CLOUD_FUNCTION
Clouds: GCP
FID: 60001128
FType: Privilege escalation and lateral movement risk due to a publicly exposed and vulnerable GCP Cloud Function with primitive basic role assigned
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/privilege-escalation-and-lateral-movement-risk-due-to-a-publicly-exposed-and-vulnerable-gcp

## Description

Improperly configured Cloud Functions with overly permissive roles expose GCP environments to privilege escalation and lateral movement. Malicious actors can exploit publicly accessible vulnerabilities in these functions to gain unauthorized access. Attackers might leverage known vulnerabilities in publicly exposed Cloud Functions. Exploiting these vulnerabilities, coupled with the broad permissions granted by roles like 'roles/editor' or 'roles/owner', allows attackers to escalate privileges and move laterally within the GCP environment, potentially compromising sensitive data or resources. Mitigation involves immediately restricting public access to Cloud Functions and applying necessary security patches to address any known vulnerabilities. Implement the principle of least privilege, assigning only the minimum necessary roles to each function. Regularly review and update role assignments to prevent unnecessary permissions. To prevent future occurrences, enforce strict access control policies, regularly scan for vulnerabilities, and implement robust monitoring to detect suspicious activity. Prioritize patching known vulnerabilities and routinely review and minimize the permissions assigned to Cloud Functions.

## Remediation

[PUBLIC_ACCESS] It is recommended to review and add appropriate, but restrictive roles before revoking access. To revoke access from 'allusers'/'allAuthenticatedUsers', follow the below mentioned steps: Login to GCP console Navigate to service 'Cloud Functions' Click on the function on which the alert is generated Go to tab 'PERMISSIONS' Review the roles to see if 'allusers'/'allAuthenticatedUsers' is present Click on the delete icon to revoke access from 'allusers'/'allAuthenticatedUsers' On Pop-up select the check box to confirm Click on 'REMOVE' [MISCONFIGURATION] It is recommended to the principle of least privilege for granting access. To assign desired service account to the cloud funtion, please refer to the URL given below: https://cloud.google.com/functions/docs/securing/function-identity#individual To update priviledges granted to a service account, please refer to the URL given below: https://cloud.google.com/iam/docs/granting-changing-revoking-access [VULNERABILITY] Investigate, assess, prioritize, and patch high or critical vulnerabilities 1: Investigate the affected software or package. Understand what the vulnerability is, what it affects, and how it can potentially be exploited. 2: Determine the exploitability of the vulnerability based on your system's configurations and environment. For instance, if the vulnerable software is not currently running or if the package is not in use, it may not be exploitable. 3: Prioritize the vulnerabilities that can be exploited remotely as they pose a higher risk. Once prioritized, apply patches or updates to fix the vulnerabilities. If patches are not immediately available, consider implementing temporary workarounds or mitigations to reduce the risk until a patch is released.
