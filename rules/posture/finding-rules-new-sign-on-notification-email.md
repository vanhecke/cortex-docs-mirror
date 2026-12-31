# New sign-on notification email
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: OKTA_INSTANCE
FID: 160000037
FType: New sign-on notification email is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/new-sign-on-notification-email

## Description

End users receive an email notification if they sign in from a new or unrecognized client. This email contains user sign-on details such as the web browser and operating system used to sign in, in addition to the time and location of authentication. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: From the Admin Console, click Security > General. Go to 'Security notification emails' section and Click 'Edit'. Select the recommended value from the 'New sign-on notification email' dropdown. Click 'Save'.
