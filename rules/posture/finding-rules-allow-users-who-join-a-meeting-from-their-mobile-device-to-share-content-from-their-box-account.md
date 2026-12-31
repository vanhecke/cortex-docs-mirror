# Allow users who join a meeting from their mobile device to share content from their Box account.
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: ZOOM_ACCOUNT
FID: 160002424
FType: Allow users who join a meeting from their mobile device to share content from their Box account. is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/allow-users-who-join-a-meeting-from-their-mobile-device-to-share-content-from-their-box-account

## Description

Whether to allow users who join a meeting from their mobile device to share content from their Box account. Recommended Value: Should be equal to [ false ]

## Remediation

Remediation Instructions: Join a Zoom meeting on a mobile device (Android or iOS). Tap "Share Content" in the meeting controls. Select "Box" from the list of sharing options. If it's the first time using Box with Zoom, the user will be prompted to authorize Zoom to access their Box account. The user can then browse their Box files and select a document to share.
