# Block meeting hosts from viewing their meeting cloud recordings
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: ZOOM_ACCOUNT
FID: 160002435
FType: Meeting hosts from viewing their meeting cloud recordings is not blocked
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/block-meeting-hosts-from-viewing-their-meeting-cloud-recordings

## Description

If set to true, meeting hosts cannot view their meeting cloud recordings. Only the admins who have recording management privilege can access them. Recommended Value: Should be equal to [ false ]

## Remediation

Remediation Instructions: Go to your Zoom settings (zoom.us) as an admin (Account Management > Account Settings > Recording tab). Under "Cloud recording downloads," choose "Only authenticated users can view cloud recordings" (or similar wording). Enable "Require authentication to view cloud recordings". Optionally, add password protection, disable downloads, or restrict by email domain in the same section.
