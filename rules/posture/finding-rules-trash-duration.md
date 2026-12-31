# Trash duration
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: CISCO_DUO_INSTANCE
FID: 160000809
FType: Trash duration is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/trash-duration

## Description

Users can be manually or automatically moved to trash depending on your settings. Recommended Value: At most [ 7 ]

## Remediation

Remediation Instructions: Log in to the Cisco Admin Portal using your administrator credentials. Click on the Settings tab in the navigation menu. Select User Deletion from the settings options. Navigate to the Trash Duration section. Set the duration for which users remain in the trash before being permanently deleted. Recommended setting: 7 days. Save your changes to apply the trash duration setting.
