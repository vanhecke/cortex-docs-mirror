# Anonymous or Everyone in Pre-Windows 2000 Compatible Access group
Sev: Medium
Type: Detection
Cat: IDENTITY
Module: ITDR
Assets: AD_GROUP
Clouds: ON_PREM
GenFinding: no
Tactic: TA0007 (TA0007); TA0043 (TA0043)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/anonymous-or-everyone-in-pre-windows-2000-compatible-access-group

## Description

Identifies when the Anonymous Logon or Everyone groups are members of the Pre-Windows 2000 Compatible Access group. This configuration allows anonymous access to Active Directory contents on domain controllers, enabling unauthenticated enumeration of users, groups, and other directory objects. This is a legacy compatibility mechanism that should be disabled in modern environments.

## Remediation

Remove the Anonymous Logon and Everyone groups from the Pre-Windows 2000 Compatible Access group. Ensure that the Authenticated Users group remains as a member if needed for backward compatibility. After making changes, reboot each domain controller for the changes to take effect.
