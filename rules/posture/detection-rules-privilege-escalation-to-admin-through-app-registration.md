# Privilege escalation to admin through App Registration
Sev: High
Type: Detection
Cat: IDENTITY
Module: CIEM
Assets: AZURE_ACTIVE_DIRECTORY_USER
Clouds: AZURE
GenFinding: no
Tactic: TA0004 (TA0004)
Tech: T1078.004 (T1078.004)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/privilege-escalation-to-admin-through-app-registration

## Description

Identifies entities which are granted a combination of permissions that when used in conjunction, could result in gaining admin permissions through app registrations. This introduces unnecessary risk to the environment, adding a potential privilege escalation path to be exploited by adversaries.

## Remediation

AZURE: Azure Active Directory User - Remove the Azure AD User from groups that grant the violating permissions, Revoke violating role assignments from the Azure AD User
