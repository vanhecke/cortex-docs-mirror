# Enabled 'email notification delivery for this enterprise is restricted to verified or approved domains' for Github
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_365_TENANT
FID: 160000364
FType: Enabled 'email notification delivery for this enterprise is restricted to verified or approved domains' for Github is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/enabled-email-notification-delivery-for-this-enterprise-is-restricted-to-verified-or-approved

## Description

Restrict email notifications in GitHub to verified or approved domains only, enhancing email security. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: In top right corner of GitHub, click your profile photo, then click Your organizations > Next to the organization, click Settings. Go to Security > Verified & approved domains. Add a new domain and verify it. Check "Restrict email notifications to only approved or verified domains." option.
