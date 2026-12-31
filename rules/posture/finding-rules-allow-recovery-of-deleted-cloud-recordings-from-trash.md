# Allow recovery of deleted cloud recordings from trash
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: ZOOM_ACCOUNT
FID: 160002431
FType: Allow recovery of deleted cloud recordings from trash is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/allow-recovery-of-deleted-cloud-recordings-from-trash

## Description

Allow recovery of deleted cloud recordings from trash. If the value of this field is set to true, deleted cloud recordings will be kept in trash for 30 days after deletion and can be recovered within that period. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Go to your Zoom settings (zoom.us) as an admin (Account Management > Account Settings > Recording tab). Find the setting related to trash or deleted recordings. The label might vary slightly depending on your Zoom version, but it will be similar to "Allow recovery of deleted cloud recordings from trash" or "Cloud recording trash retention period". If there is a simple toggle or checkbox: Toggle it ON (blue) or check the box to enable the trash/recovery functionality. If there is a dropdown menu or a field to specify the retention period: Select or enter "30 days" (or your desired retention period). Some Zoom accounts may allow customization of this period, while others may have a fixed 30-day retention.
