# Unauthorized access risk due to a publicly exposed and vulnerable GCP Cloud Function
Sev: High
Type: Detection
Cat: POSTURE
Module: CSPM
Assets: GOOGLE_CLOUD_FUNCTION
Clouds: GCP
FID: 60001121
FType: Unauthorized access risk due to a publicly exposed and vulnerable GCP Cloud Function
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/unauthorized-access-risk-due-to-a-publicly-exposed-and-vulnerable-gcp-cloud-function

## Description

Publicly accessible GCP Cloud Functions with critical or high vulnerabilities pose a significant security risk. Exploitation could lead to unauthorized access, data breaches, and service disruption. Attackers might leverage publicly exposed endpoints to scan for known vulnerabilities. Successful exploitation could grant them control over the function, potentially leading to data exfiltration, modification, or denial-of-service attacks. This compromises confidentiality, integrity, and availability. Mitigation involves immediately patching the vulnerabilities in the Cloud Functions. Restricting network access to only authorized IP addresses or Virtual Private Clouds (VPCs) further enhances security. Employing least privilege access control limits the potential impact of a compromise. To prevent future issues, regularly scan for vulnerabilities using automated tools. Implement a strong access control policy, enforcing the principle of least privilege. Immediately remediate any identified vulnerabilities and ensure network configurations prevent public exposure of sensitive functions.

## Remediation

[PUBLIC_ACCESS] It is recommended to review and add appropriate, but restrictive roles before revoking access. To revoke access from 'allusers'/'allAuthenticatedUsers', follow the below mentioned steps: Login to GCP console Navigate to service 'Cloud Functions' Click on the function on which the alert is generated Go to tab 'PERMISSIONS' Review the roles to see if 'allusers'/'allAuthenticatedUsers' is present Click on the delete icon to revoke access from 'allusers'/'allAuthenticatedUsers' On Pop-up select the check box to confirm Click on 'REMOVE' [VULNERABILITY] Investigate, assess, prioritize, and patch high or critical vulnerabilities 1: Investigate the affected software or package. Understand what the vulnerability is, what it affects, and how it can potentially be exploited. 2: Determine the exploitability of the vulnerability based on your system's configurations and environment. For instance, if the vulnerable software is not currently running or if the package is not in use, it may not be exploitable. 3: Prioritize the vulnerabilities that can be exploited remotely as they pose a higher risk. Once prioritized, apply patches or updates to fix the vulnerabilities. If patches are not immediately available, consider implementing temporary workarounds or mitigations to reduce the risk until a patch is released.
