# Notify user when host licenses are running low
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: ZOOM_ACCOUNT
FID: 160002352
FType: Notify user when host licenses are running low is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/notify-user-when-host-licenses-are-running-low

## Description

Notify user when host licenses are running low. Recommended Value: Should be equal to [ false ]

## Remediation

Remediation Instructions: Go to zoom.us and sign in as an admin with privileges to edit account settings. In the navigation menu, click "Account Management" then "Account Settings". In the "Email Notification" section, find the setting "When host licenses are running low". Toggle the setting to enable it. Specify the ratio of licenses that need to be assigned to trigger the email notification.
