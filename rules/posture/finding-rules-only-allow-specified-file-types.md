# Only allow specified file types
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: ZOOM_ACCOUNT
FID: 160002331
FType: Only allow specified file types is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/only-allow-specified-file-types

## Description

Only allow specified file types. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Go to zoom.us and sign in with admin credentials. Click "Account Management" then "Account Settings". Click the "Team Chat" tab. Under "Sharing", ensure "Users can share files in chats and channels" is enabled. Below that, find "Only allow specified file types". Check the box next to "Only allow specified file types". Enter the allowed file extensions (e.g., .pdf, .docx, .xlsx) separated by commas.
