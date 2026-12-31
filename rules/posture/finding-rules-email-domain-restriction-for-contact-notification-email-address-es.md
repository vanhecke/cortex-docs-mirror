# Email Domain Restriction for Contact/Notification Email Address(es)
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: PAGERDUTY_INSTANCE
FID: 160001630
FType: Email Domain Restriction for Contact/Notification Email Address(es) is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/email-domain-restriction-for-contact-notification-email-address-es

## Description

This setting allows to restrict users to only use domains that are in the allow list when user change (or create) their contact email addresses. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Log into the application. Click on the 'Profile' icon at the top right corner. Click on the 'Account Settings' option. Click on the 'Account Settings' tab. Navigate to the 'Email Domain Restriction' section. Select suggested values for the 'Contact/Notifications Email Address(es)' checkbox. Enter the valid email domain in 'Email Domain Allow List' text field. Click on the 'Update Email Domain Settings' button.
