# Always display Zoom Meeting as the meeting topic setting
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: ZOOM_ACCOUNT
FID: 160002447
FType: Always display Zoom Meeting as the meeting topic setting is not properly configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/always-display-zoom-meeting-as-the-meeting-topic-setting

## Description

Whether to enable the Always display Zoom Meeting as the meeting topic setting. Recommended Value: Should be equal to [ false ]

## Remediation

Remediation Instructions: Go to your Zoom settings (zoom.us). Go to Account Management > Account Settings. Under "Schedule Meeting," find "Always display 'Zoom Meeting' as the meeting topic". Toggle this setting.
