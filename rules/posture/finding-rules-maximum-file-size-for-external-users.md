# Maximum file size for external users
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: ZOOM_ACCOUNT
FID: 160002334
FType: Maximum file size for external users is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/maximum-file-size-for-external-users

## Description

Maximum file size that external users can upload. Recommended Value: Should be equal to [ 50 ]

## Remediation

Remediation Instructions: Go to zoom.us and sign in with admin credentials. Click "Account Management" then "Account Settings". Click the "Team Chat" tab. Under "Sharing", ensure "Users can share files in chats and channels" is enabled. Below that, find "Maximum file size". Check the box next to "Maximum file size". Enter the desired maximum file size in MB (up to 1 GB). Crucially, click the "Restrict for External Contacts" link. This will open a separate setting specifically for external users. Check the box next to "Maximum file size" under the "Restrict for External Contacts" section.
