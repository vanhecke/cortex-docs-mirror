# Only signed in users with a specific domain can join meetings
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: ZOOM_ACCOUNT
FID: 160002438
FType: Only signed in users with a specific domain can join meetings is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/only-signed-in-users-with-a-specific-domain-can-join-meetings

## Description

Only signed in users with a specific domain can join meetings. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Go to your Zoom settings (zoom.us) as an admin (Account Management > Account Settings > Meeting tab). Under "Security", find "Only authenticated users can join meetings" and enable it. Next to the now enabled setting, you'll see an "Edit" button. Click it. Choose the option that allows specifying domains (it might be called "Zoom users with specified domains" or similar). Enter the allowed domain(s) (e.g., yourcompany.com). You can enter multiple domains separated by commas.
