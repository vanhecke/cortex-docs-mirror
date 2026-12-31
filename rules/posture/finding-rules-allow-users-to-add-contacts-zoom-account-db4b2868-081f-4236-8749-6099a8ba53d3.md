# Allow users to add contacts
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: ZOOM_ACCOUNT
FID: 160002342
FType: Allow users to add contacts from team chat is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/allow-users-to-add-contacts-zoom-account-db4b2868-081f-4236-8749-6099a8ba53d3

## Description

By disabling this setting, users will not be able to add contacts. Recommended Value: Should be equal to [ false ]

## Remediation

Remediation Instructions: Go to zoom.us and sign in with admin credentials. Click "Account Management" then "Account Settings". Click the "Team Chat" tab. Under the "Security" section, find "Schedule a meeting from chat or channel". Toggle this setting to enable or disable it.
