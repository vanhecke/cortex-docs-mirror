# Cloud Log tampering risk due to a publicly exposed and vulnerable GCP Cloud Function with permissions to disrupt logging
Sev: Critical
Type: Detection
Cat: POSTURE
Module: CSPM
Assets: GOOGLE_CLOUD_FUNCTION
Clouds: GCP
FID: 60001130
FType: Cloud Log tampering risk due to a publicly exposed and vulnerable GCP Cloud Function with permissions to disrupt logging
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/cloud-log-tampering-risk-due-to-a-publicly-exposed-and-vulnerable-gcp-cloud-function-with

## Description

Publicly exposed, vulnerable GCP Cloud Functions with permissions to manipulate logs pose a significant security risk. Malicious actors could compromise these functions, gaining unauthorized access to log data and potentially covering their tracks. Attackers could exploit this attack path by leveraging publicly accessible vulnerabilities in the Cloud Function. Successful exploitation would grant them permissions to delete, update, or modify log metrics, sinks, and buckets. This could lead to data loss, compromised auditing capabilities, and difficulty in incident response. Mitigate this risk by immediately patching identified vulnerabilities in the Cloud Functions. Prioritize least privilege access control; ensure only necessary permissions, such as 'logging.logMetrics.view', 'logging.buckets.list', and 'logging.sinks.list', are granted to the Cloud Function. Regularly review and update permissions assigned to all cloud functions. To prevent future occurrences, enforce strict access controls for all Cloud Functions. Regularly scan for vulnerabilities, and implement robust patching strategies. Proactively review and minimize permissions assigned to all Cloud Functions.

## Remediation

[PUBLIC_ACCESS] It is recommended to review and add appropriate, but restrictive roles before revoking access. To revoke access from 'allusers'/'allAuthenticatedUsers', follow the below mentioned steps: Login to GCP console Navigate to service 'Cloud Functions' Click on the function on which the alert is generated Go to tab 'PERMISSIONS' Review the roles to see if 'allusers'/'allAuthenticatedUsers' is present Click on the delete icon to revoke access from 'allusers'/'allAuthenticatedUsers' On Pop-up select the check box to confirm Click on 'REMOVE' [PERMISSION] Remediation steps: Log in to the GCP console Navigate to the Cloud Function Navigate to the IAM service Find the binding between the service account used by the function instance and the Admin role Remove the binding Create a new binding with predefined or custom role without risky permissions, if necessary. Repeat if there is a binding of the service account with another Admin role [VULNERABILITY] Investigate, assess, prioritize, and patch high or critical vulnerabilities 1: Investigate the affected software or package. Understand what the vulnerability is, what it affects, and how it can potentially be exploited. 2: Determine the exploitability of the vulnerability based on your system's configurations and environment. For instance, if the vulnerable software is not currently running or if the package is not in use, it may not be exploitable. 3: Prioritize the vulnerabilities that can be exploited remotely as they pose a higher risk. Once prioritized, apply patches or updates to fix the vulnerabilities. If patches are not immediately available, consider implementing temporary workarounds or mitigations to reduce the risk until a patch is released.
