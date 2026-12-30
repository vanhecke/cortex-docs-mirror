# Privilege escalation to 365 reader through App Registration

ID: posture/detection-rules-privilege-escalation-to-365-reader-through-app-registration
Severity: High
Type: Detection
MITRE: T1078.004 (T1078.004) (T1078.004)
Tactics: TA0004 (TA0004) (TA0004)
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Identifies entities which are granted a combination of permissions that when used in conjunction, could result in gaining 365 reader permissions through app registrations. This introduces unnecessary risk to the environment, adding a potential privilege escalation path to be exploited by adversaries.

## Response

AZURE: Azure Active Directory User - Remove the Azure AD User from groups that grant the violating permissions, Revoke violating role assignments from the Azure AD User
