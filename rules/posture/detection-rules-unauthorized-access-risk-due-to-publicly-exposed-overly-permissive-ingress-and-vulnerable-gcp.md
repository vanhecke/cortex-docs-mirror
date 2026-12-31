# Unauthorized access risk due to publicly exposed, overly permissive ingress and vulnerable GCP Cloud Function
Sev: High
Type: Detection
Cat: POSTURE
Module: CSPM
Assets: GOOGLE_CLOUD_FUNCTION
Clouds: GCP
FID: 60001127
FType: Unauthorized access risk due to publicly exposed, overly permissive ingress and vulnerable GCP Cloud Function
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/unauthorized-access-risk-due-to-publicly-exposed-overly-permissive-ingress-and-vulnerable-gcp

## Description

Publicly exposed GCP Cloud Functions with overly permissive 'ingress' settings and critical/high vulnerabilities pose a significant security risk. Attackers can easily exploit these vulnerabilities to gain unauthorized access and compromise the confidentiality, integrity, and availability of sensitive data and resources. Malicious actors could leverage known exploits to execute arbitrary code within the function. Overly permissive 'ingress' allows unauthenticated access, enabling attackers to bypass authentication mechanisms and potentially gain complete control over the underlying infrastructure. This exposes the organization to data breaches, service disruptions, and reputational damage. Mitigation involves immediately restricting public access to the Cloud Function. Configure 'ingress' settings to allow only trusted sources, such as specific internal networks or authorized services. Furthermore, promptly patch all critical and high vulnerabilities identified in the function's codebase and dependencies. To prevent future occurrences, enforce strict access control policies for all Cloud Functions. Regularly scan for vulnerabilities and implement automated patching mechanisms. Proactively review and restrict 'ingress' settings to the least privilege necessary. Prioritize security best practices throughout the software development lifecycle.

## Remediation

[PUBLIC_ACCESS] It is recommended to review and add appropriate, but restrictive roles before revoking access. To revoke access from 'allusers'/'allAuthenticatedUsers', follow the below mentioned steps: Login to GCP console Navigate to service 'Cloud Functions' Click on the function on which the alert is generated Go to tab 'PERMISSIONS' Review the roles to see if 'allusers'/'allAuthenticatedUsers' is present Click on the delete icon to revoke access from 'allusers'/'allAuthenticatedUsers' On Pop-up select the check box to confirm Click on 'REMOVE' [MISCONFIGURATION] Login to GCP console Navigate to 'Cloud Functions' service (Left Panel) Click on the alerting function Click on 'EDIT' Click on 'Runtime, build, connections and security settings' drop-down to get the detailed view Click on the 'CONNECTIONS' tab In 'Ingress settings', select either 'Allow internal traffic only' or 'Allow internal traffic and traffic from Cloud Load Balancing' Click on 'NEXT' Click on 'DEPLOY' [VULNERABILITY] Investigate, assess, prioritize, and patch high or critical vulnerabilities 1: Investigate the affected software or package. Understand what the vulnerability is, what it affects, and how it can potentially be exploited. 2: Determine the exploitability of the vulnerability based on your system's configurations and environment. For instance, if the vulnerable software is not currently running or if the package is not in use, it may not be exploitable. 3: Prioritize the vulnerabilities that can be exploited remotely as they pose a higher risk. Once prioritized, apply patches or updates to fix the vulnerabilities. If patches are not immediately available, consider implementing temporary workarounds or mitigations to reduce the risk until a patch is released.
