# Allow host to disable participant video when scheduling a meeting
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: ZOOM_ACCOUNT
FID: 160002442
FType: Allow host to disable participant video when scheduling a meeting is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/allow-host-to-disable-participant-video-when-scheduling-a-meeting

## Description

Allow host to disable participant video when scheduling a meeting. Recommended Value: Should be equal to [ false ]

## Remediation

Remediation Instructions: Go to your Zoom settings (zoom.us). Go to Account Management > Account Settings. Under "Schedule Meeting", find "Participants video". Ensure the main "Participants video" setting is toggled ON (blue). This makes the option available during scheduling.
