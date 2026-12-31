# Default Permissions
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: DATADOG_TENANT
FID: 160000233
FType: Default Permissions is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/default-permissions

## Description

Users with the User Access Manage permission can always add members, remove members, and override this setting for any team. Users with the Teams Manage permission can always edit team details and override this setting for any team. Recommended Value: Should be equal to [ user_access_manage ]

## Remediation

Remediation Instructions: On the team directory page, click Teams Settings. Select one of the options under Default Permissions. Click save.
