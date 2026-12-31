# Two-step verification optional for specific members
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: DROPBOX_TEAM
FID: 160000905
FType: Malware shared by a team member is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/two-step-verification-optional-for-specific-members

## Description

Make enabling two-step verification optional for some members—even when it’s required for the team. Recommended Value: Should be equal to [ false ]

## Remediation

Remediation Instructions: Log into the dropbox application. Click on 'Admin console' menu from left menu bar. Click on 'Settings' menu from left menu bar. Click on 'Two-step verification' option under 'Authentication' section. Select suggested value for 'Optional for specific members' dropdown. Click on 'Save' button.
