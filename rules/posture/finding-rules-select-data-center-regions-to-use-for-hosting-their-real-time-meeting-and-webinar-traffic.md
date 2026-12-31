# Select data center regions to use for hosting their real-time meeting and webinar traffic.
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: ZOOM_ACCOUNT
FID: 160002375
FType: Select data center regions to use for hosting their real-time meeting and webinar traffic. is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/select-data-center-regions-to-use-for-hosting-their-real-time-meeting-and-webinar-traffic

## Description

If set to true, account owners and admins on paid accounts can select data center regions to use for hosting their real-time meeting and webinar traffic. These regions can be provided in the data_center_regions field. If set to false, the regions cannot be customized and the default regions will be used. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Sign in to the Zoom web portal (zoom.us) as an admin with privileges to edit account settings. Go to Account Management > Account Settings. Click the General tab. Under the "Data & Storage" section, find the setting "Customize data centers for meeting/webinar/whiteboard/note/docs data". Toggle the Setting.
