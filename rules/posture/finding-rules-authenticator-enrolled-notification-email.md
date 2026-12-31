# Authenticator enrolled notification email
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: OKTA_INSTANCE
FID: 160000038
FType: Authenticator enrolled notification email is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/authenticator-enrolled-notification-email

## Description

End users are sent a confirmation email if they or an admin enroll in a new authenticator for their account. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: From the Admin Console, click Security > General. Go to 'Security notification emails' section and Click 'Edit'. Select the recommended value from the 'MFA enrolled notification email' dropdown. Click 'Save'.
