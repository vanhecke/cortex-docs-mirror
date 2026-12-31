# Allow hosts to assign participants as interpreters who can interpret one language into another in real-time
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: ZOOM_ACCOUNT
FID: 160002385
FType: Allow hosts to assign participants as interpreters who can interpret one language into another in real-time is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/allow-hosts-to-assign-participants-as-interpreters-who-can-interpret-one-language-into-another

## Description

Whether to allow hosts to assign participants as interpreters who can interpret one language into another in real-time. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Go to zoom.us and sign in with admin credentials. Click "Account Management" then "Account Settings". Click the "Meeting" tab. Under "In Meeting (Advanced)", find the setting "Language interpretation". Toggle the setting.
