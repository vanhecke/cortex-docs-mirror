# Set who can create and manage collections
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: ZOHO_WORKDRIVE_ORGANIZATION
FID: 160002978
FType: Who can create and manage collections is not set
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/set-who-can-create-and-manage-collections

## Description

Enable this option to let your team users create collections to request files from other users and manage existing collections. Recommended Value: Should be equal to [ Anyone on the Team ]

## Remediation

Remediation Instructions: Log into the application. Click on the profile icon from the top right corner. Click on Admin Console. Click on 'Settings' from the left panel. Click on the 'Sharing' option. Navigate to the 'Enable collections' section. Enable the 'Enable collections' toggle button.
