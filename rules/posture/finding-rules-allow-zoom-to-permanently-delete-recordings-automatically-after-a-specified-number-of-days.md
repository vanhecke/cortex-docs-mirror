# Allow Zoom to permanently delete recordings automatically after a specified number of days
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: ZOOM_ACCOUNT
FID: 160002434
FType: Allow Zoom to permanently delete recordings automatically after a specified number of days is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/allow-zoom-to-permanently-delete-recordings-automatically-after-a-specified-number-of-days

## Description

Allow Zoom to permanently delete recordings automatically after a specified number of days. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Go to your Zoom settings (zoom.us). Go to Account Management, then Account Settings. Find the setting related to automatic deletion. The label might vary slightly depending on your Zoom version, but it will be similar to "Automatically delete cloud recordings after" or "Cloud recordings auto-deletion".
