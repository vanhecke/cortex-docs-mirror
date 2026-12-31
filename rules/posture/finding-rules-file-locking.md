# File Locking
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: DROPBOX_TEAM
FID: 160000946
FType: File Locking is not restricted
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/file-locking

## Description

File locking is a feature that prevents a file from being edited. This allows teams and collaborators to coordinate who is editing a file and avoid conflicted copies. Recommended Value: Should be equal to [ On ]

## Remediation

Remediation Instructions: Log into the application. Click on 'Admin console' from the left panel. Click on settings. Under Products > Dropbox > Go to Content section Click on Lock Editing Click the Toggle button Click on save button
