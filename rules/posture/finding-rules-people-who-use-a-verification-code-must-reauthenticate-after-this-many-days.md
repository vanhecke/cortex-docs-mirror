# People who use a verification code must reauthenticate after this many days
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_SHAREPOINT_TENANT
FID: 160001422
FType: People who use a verification code must reauthenticate after this many days is not required
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/people-who-use-a-verification-code-must-reauthenticate-after-this-many-days

## Description

If people who use a verification code have selected to "stay signed in" in the browser, they must prove they can still access the account they used to redeem the sharing invitation by entering a code sent to that account. If Azure B2B collaboration is enabled, the Microsoft Entra setting is used instead of this setting. Recommended Value: Should be equal to [ 15 ]

## Remediation

Remediation Instructions: Log into the Microsoft Sharepoint Admin portal https://-admin.sharepoint.com/. Click on 'sharing' under policies. Select suggested value for 'People who use a verification code must reauthenticate after this many days' checkbox. Click on 'Save' button.
