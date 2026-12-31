# Whether to restrict the file size
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: ZOOM_ACCOUNT
FID: 160002332
FType: Whether to restrict the file size is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/whether-to-restrict-the-file-size

## Description

Whether to restrict the file size uploaded to chat. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Go to zoom.us and sign in with admin credentials. Click "Account Management" then "Account Settings". Click the "Team Chat" tab. Under "Sharing", ensure "Users can share files in chats and channels" is enabled. Below that, find "Maximum file size". Check the box next to "Maximum file size". Enter the desired maximum file size in MB (up to 1 GB).
