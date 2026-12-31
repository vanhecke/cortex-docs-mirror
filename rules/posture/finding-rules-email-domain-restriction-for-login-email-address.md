# Email Domain Restriction for Login Email Address
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: PAGERDUTY_INSTANCE
FID: 160001629
FType: Email Domain Restriction for Login Email Address is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/email-domain-restriction-for-login-email-address

## Description

This setting allows to restrict users to only use domains that are in the allow list when users change (or create) their login. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Log into the application. Click on the 'Profile' icon at the top right corner. Click on the 'Account Settings' option. Click on the 'Account Settings' tab. Navigate to the 'Email Domain Restriction' section. Select suggested values for the 'Login Email Address' checkbox. Enter the valid email domain in 'Email Domain Allow List' text field. Click on the 'Update Email Domain Settings' button.
