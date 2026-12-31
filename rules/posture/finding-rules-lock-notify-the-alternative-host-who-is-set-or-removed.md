# Lock: Notify the alternative host who is set or removed
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: ZOOM_ACCOUNT
FID: 160002473
FType: Notify the alternative host who is set or removed is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/lock-notify-the-alternative-host-who-is-set-or-removed

## Description

Notify the alternative host who is set or removed. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Go to your Zoom settings (zoom.us). Go to Account Management > Account Settings > Meeting tab. Under "Email Notification", find "When an alternative host is added or removed from a meeting". Toggle this setting.
