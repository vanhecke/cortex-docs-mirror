# Instant and scheduled meetings that users can join via client or Zoom Rooms systems are passcode-protected
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: ZOOM_ACCOUNT
FID: 160002462
FType: Instant and scheduled meetings that users can join via client or Zoom Rooms systems are passcode-protected is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/instant-and-scheduled-meetings-that-users-can-join-via-client-or-zoom-rooms-systems-are

## Description

Whether all instant and scheduled meetings that users can join via client or Zoom Rooms systems are passcode-protected. Personal meeting ID (PMI) meetings are not included in this setting. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Go to your Zoom settings (zoom.us). Go to Account Management > Account Settings > Meeting tab. Under "Security," find "Require a passcode for scheduling new meetings". Toggle this setting.
