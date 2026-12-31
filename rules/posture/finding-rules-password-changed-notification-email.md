# Password changed notification email
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: OKTA_INSTANCE
FID: 160000040
FType: Password changed notification email is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/password-changed-notification-email

## Description

End users receive an email notification if they change or reset the password for their account. This email contains password reset details such as the time and location of the password reset. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: From the Admin Console, click Security > General. Go to 'Security notification emails' section and Click 'Edit'. Select the recommended value from the 'Password changed notification email' dropdown. Click 'Save'.
