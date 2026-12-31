# Disable 'Allow members to view dependency insights' for Github
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_365_TENANT
FID: 160000363
FType: Allow members to view dependency insights' for Github is not disabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/disable-allow-members-to-view-dependency-insights-for-github

## Description

Prevent members from viewing dependency insights in GitHub to restrict access to sensitive information. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: In top right corner of GitHub, click your profile photo, then click Your organizations > Next to the organization, click Settings. Go to Access > Member privileges. Disable "Allow members to view dependency insights" option in the "Member organization permissions" section.
