# Zoom Meeting as the topic for already-scheduled meetings
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: ZOOM_ACCOUNT
FID: 160002448
FType: Zoom Meeting as the topic for already-scheduled meetings is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/zoom-meeting-as-the-topic-for-already-scheduled-meetings

## Description

Whether to display Zoom Meeting as the topic for already-scheduled meetings. Recommended Value: Should be equal to [ false ]

## Remediation

Remediation Instructions: Go to your Zoom settings (zoom.us). Go to Account Management > Account Settings. Under "Schedule Meeting," find "Always display 'Zoom Meeting' as the meeting topic". Toggle this setting. Crucially, also check the box that says "Apply this setting to existing meetings."
