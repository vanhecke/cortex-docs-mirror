# End User Password Security
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: ZENDESK_INSTANCE
FID: 160002251
FType: End User Password Security is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/end-user-password-security

## Description

Defines password complexity and reset rules for end users accessing the Help Center or community. Recommended Value: Should be equal to [ Recommended ]

## Remediation

Remediation Instructions: Log in to your Zendesk instance as an admin. Open Admin Center → Account → Security → End Users. Scroll to the Help Center and Community section. Set the password policy to “Recommended” to enforce secure password requirements. Click Save to apply the policy.
