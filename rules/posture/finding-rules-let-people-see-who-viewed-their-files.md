# Let people see who viewed their files
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: DROPBOX_TEAM
FID: 160000923
FType: Let people see who viewed their files is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/let-people-see-who-viewed-their-files

## Description

With viewer info, you can see if someone is currently looking at a file. Depending on the Dropbox plan you have, you may also be able to see when someone last viewed a file. Recommended Value: Should be one of these values: [ Off completely ], [ Off by default ]

## Remediation

Remediation Instructions: Log into the dropbox application. Click on 'Admin console' menu from left menu bar. Click on 'Settings' menu from left menu bar. Click on 'Viewer info' option under 'Content' section. Select suggested value for 'Show viewer info on files' dropdown. Click on 'Save' button.
