# Authenticator reset notification email
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: OKTA_INSTANCE
FID: 160000039
FType: Authenticator reset notification email is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/authenticator-reset-notification-email

## Description

End users are sent an email if they or an admin reset an authenticator for their account. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: From the Admin Console, click Security > General. Go to 'Security notification emails' section and Click 'Edit'. Select the recommended value from the 'MFA reset notification email' dropdown. Click 'Save'.
