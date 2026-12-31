# Cloud recordings are only accessible to account members
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: ZOOM_ACCOUNT
FID: 160002430
FType: Cloud recordings are only accessible to account members is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/cloud-recordings-are-only-accessible-to-account-members

## Description

Cloud recordings are only accessible to account members. People outside of your organization cannot open links that provide access to cloud recordings. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Go to zoom.us and sign in with admin credentials. Go to Account Management > Account Settings. Click the Recording tab. "Only authenticated users can view cloud recordings" or similar: This is the setting you're describing. When enabled, only users who are logged into a Zoom account within your organization can access the recordings.
