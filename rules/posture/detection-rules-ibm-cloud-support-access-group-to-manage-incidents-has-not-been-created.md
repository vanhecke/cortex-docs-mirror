# IBM Cloud Support Access Group to manage incidents has not been created
Sev: Informational
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: IBM_IAM_POLICY
Clouds: IBM_CLOUD
FID: 60000866
FType: IBM Cloud Support Access Group to manage incidents has not been created
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1685 (T1685)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/ibm-cloud-support-access-group-to-manage-incidents-has-not-been-created

## Description

An IBM Cloud account without a support access group has no pre-authorised path for IBM Support to work an incident, so access has to be arranged under pressure while an outage or security event is already in progress. The recommended practice is to create an access group ahead of time, grant it only the roles support genuinely needs, and add members when a case is opened. An account missing that group has no such arrangement, so when an incident arrives the response is to improvise: someone grants broad permissions to an individual identity, often 'Administrator' at account scope, because it is the fastest way to unblock the work. Permissions granted that way are rarely revoked once the case closes, and they are not reviewed as a group, so they accumulate as standing access that nobody owns. The absence of the group also means there is no single place to audit what support was permitted to see, which weakens incident reconstruction and complicates any later regulatory review of who reached the account and when. Create a dedicated support access group in every account, scope its policies to the minimum the support workflow requires rather than granting 'Administrator', and leave it empty until a case is active. Add members only for the duration of the case, remove them when it closes, and review the group's policies on the same cadence as other privileged access.

## Remediation

Manual steps: IBM IAM Policy - Manual remediation steps: In the IBM Cloud console, Under the 'Manage' dropdown click on 'Access (IAM)', and then select Access Groups. Select 'Create Access Group'. Give the Access Group a descriptive name, for example, Support Center Viewers or Support Center Admins. Optionally, provide a brief description. Click 'Create'. Once the Access Group is created, click on the 'Access' tab. Click 'Assign Access'. Under the 'Service' section search for 'Support Center' and select. Under 'Resources' select All Resources. Select the Support Center role(s) higher than the viewer. Click add. Click Assign. Click on the 'Users' tab. Click Add users Select users from the list and click 'Add to group'.
