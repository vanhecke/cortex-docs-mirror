# Enable Password expiration policies for Atlassian
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_365_TENANT
FID: 160000349
FType: Password expiration policies for Atlassian is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/enable-password-expiration-policies-for-atlassian

## Description

Implement policies that require users to change their passwords periodically to enhance security. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: To set this policy: In Atlassian admin dashboard Go to Security and Authentication policies for every policy select edit and go to "Passwords expire every", check it and set the day to 30 days or lower.
