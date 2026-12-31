# Peer to peer connection while only two people are in a meeting
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: ZOOM_ACCOUNT
FID: 160002400
FType: Peer to peer connection while only two people are in a meeting is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/peer-to-peer-connection-while-only-two-people-are-in-a-meeting

## Description

Peer to peer connection while only two people are in a meeting. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Go to zoom.us and sign in with admin credentials. Click "Account Management" then "Account Settings". Click the "Meeting" tab. Under "In Meeting (Advanced)", locate the setting "Peer to Peer connection while only 2 people in a meeting". Toggle this setting.
