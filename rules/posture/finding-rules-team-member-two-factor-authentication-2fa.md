# Team member - Two-Factor Authentication (2FA)
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: ZENDESK_INSTANCE
FID: 160002241
FType: Team member - Two-Factor Authentication (2FA) is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/team-member-two-factor-authentication-2fa

## Description

This setting Adds a second verification step to protect agent accounts. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Log in to your Zendesk instance as an admin. Open Admin Center → Account → Security → Advanced. Scroll to the Authentication section. Find the setting for Two-Factor Authentication. Check the box labeled “Require two-factor authentication for all team members. Click Save.
