# Peer to peer listening ports range
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: ZOOM_ACCOUNT
FID: 160002401
FType: Peer to peer listening ports range is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/peer-to-peer-listening-ports-range

## Description

Peer to peer listening ports range. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Sign in to the Zoom web portal as an admin. Go to Account Management > Account Settings. Click the Meeting tab. Under "In Meeting (Advanced)", find "Peer to Peer connection while only 2 people in a meeting". Ensure that "Peer to Peer connection while only 2 people in a meeting" is enabled. Select the checkbox for "Listening ports range".
