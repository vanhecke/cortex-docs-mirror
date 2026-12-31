# Push notification
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: CISCO_DUO_INSTANCE
FID: 160000798
FType: Push notification is not required
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/push-notification

## Description

Send a push notification via Duo Mobile when a device is added, removed, password is changed, or a bypass code is generated to send an in-app notification from the Duo user's phone or tablet whenever they add or remove a Duo authentication device, change their password, or an administrator generates a bypass code. The user must have already activated Duo Mobile for use with Duo Push to receive the notification. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Log in to the Cisco Admin Portal. Click on Settings. Click on Notifications. Click on Push notification. Send a push notification via Duo Mobile when a device is added, removed, password is changed, or a bypass code is generated.
