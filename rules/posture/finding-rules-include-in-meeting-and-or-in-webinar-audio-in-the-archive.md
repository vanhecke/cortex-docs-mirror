# Include in-meeting and/or in-webinar audio in the archive.
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: ZOOM_ACCOUNT
FID: 160002432
FType: Include in-meeting and/or in-webinar audio in the archive. is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/include-in-meeting-and-or-in-webinar-audio-in-the-archive

## Description

Include in-meeting and/or in-webinar audio in the archive. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Go to your Zoom settings (zoom.us) as an admin (Account Management > Account Settings > Meeting tab). Find "Archive meetings and webinars". Enable it. Choose what to archive: Meetings, Webinars, or both. Crucially, under "Select content types to archive", make sure "Audio" is selected. You can also select "Video" and "Messages" if you want to archive those as well.
