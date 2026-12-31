# Enforce IP allow list configuration for org resources for Github
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_365_TENANT
FID: 160000365
FType: IP allow list configuration for org resources for Github is not enforced
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/enforce-ip-allow-list-configuration-for-org-resources-for-github

## Description

Implement an IP allow list for GitHub organization resources to control access based on approved IP addresses. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: In top right corner of GitHub, click your profile photo, then click Your organizations > Next to the organization, click Settings. Go to Security > Authentication security. Check "Enable IP allow list configuration for installed GitHub Apps" option.
