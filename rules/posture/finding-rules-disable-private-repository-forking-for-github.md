# Disable private repository forking for Github
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_365_TENANT
FID: 160000368
FType: Private repository forking for Github is not disabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/disable-private-repository-forking-for-github

## Description

Prohibit forking of private repositories in GitHub to protect sensitive code and data. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: In top right corner of GitHub, click your profile photo, then click Your organizations > Next to the organization, click Settings. Go to Access > Member privileges. Disable "Allow forking of private and internal repositories" option.
