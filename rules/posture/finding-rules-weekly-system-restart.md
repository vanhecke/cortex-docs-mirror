# Weekly system restart
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: ZOOM_ACCOUNT
FID: 160002458
FType: Weekly system restart is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/weekly-system-restart

## Description

Weekly system restart of the endpoint application. Recommended Value: Should be equal to [ false ]

## Remediation

Remediation Instructions: Sign in to the Zoom web portal as an admin. Go to Room Management > Zoom Rooms. You can apply this setting at different levels: Account Level: To apply to all rooms in your account, click Account Settings. Location/Floor/Room Level: To apply to specific rooms, navigate through the location hierarchy and click Edit for the desired location, floor, or room. Go to the Meeting tab (or sometimes found under "Account Profile"). Find the setting "Weekly system restart". Toggle it
