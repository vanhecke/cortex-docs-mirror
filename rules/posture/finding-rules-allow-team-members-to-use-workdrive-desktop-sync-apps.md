# Allow team members to use WorkDrive Desktop Sync apps
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: ZOHO_WORKDRIVE_ORGANIZATION
FID: 160002968
FType: Allow team members to use WorkDrive Desktop Sync apps is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/allow-team-members-to-use-workdrive-desktop-sync-apps

## Description

This setting allows team members to use the WorkDrive Sync and TrueSync apps to access files. Recommended Value: Should be equal to [ false ]

## Remediation

Remediation Instructions: Log into the application. Click on the profile icon from the top right corner. Click on Admin Console. Click on 'Settings' from the left panel. Click on the 'WorkDrive Apps' option. Toggle the 'Allow team members to use WorkDrive Desktop Sync apps' to the suggested value.
