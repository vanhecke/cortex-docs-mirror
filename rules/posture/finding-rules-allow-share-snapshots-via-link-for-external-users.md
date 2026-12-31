# Allow share snapshots via link for external users
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: WRIKE_ACCOUNT
FID: 160002902
FType: Allow share snapshots via link for external users is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/allow-share-snapshots-via-link-for-external-users

## Description

This setting allows sharing gantt chart snapshots with colleagues within and outside the Wrike account. Recommended Value: Should be equal to [ false ]

## Remediation

Remediation Instructions: Log into the application. Click on the profile icon in the top right corner. Click on 'Settings'. Click on 'Security' from the left panel. Navigate to the 'External sharing policy' section. Select the check box as suggested for 'Allow share snapshots via the link for external users' under 'Gantt Chart'. Click on the 'Save changes' button.
