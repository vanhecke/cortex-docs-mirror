# All Personal Meeting ID (PMI) meetings that users can join via client or Zoom Rooms systems are passcode-protected
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: ZOOM_ACCOUNT
FID: 160002463
FType: All Personal Meeting ID (PMI) meetings that users can join via client or Zoom Rooms systems are passcode-protected is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/all-personal-meeting-id-pmi-meetings-that-users-can-join-via-client-or-zoom-rooms-systems-are

## Description

Whether all Personal Meeting ID (PMI) meetings that users can join via client or Zoom Rooms systems are passcode-protected. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Go to your Zoom settings (zoom.us). Go to Account Management > Account Settings > Meeting tab. In the "Personal Meeting ID" section, find "Require a passcode". Toggle this setting.
