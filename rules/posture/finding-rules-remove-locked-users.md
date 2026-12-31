# Remove locked users
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: CELONIS_INSTANCE
FID: 160003006
FType: Remove locked users is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/remove-locked-users

## Description

This setting removes the user after the automatic team removal of locked users, making team governance easier. Recommended Value: Should be in range of [ 1 ] to [ 30 ]

## Remediation

Remediation Instructions: Log into the application. Navigate to and click on 'Admin & Settings' from the left panel. Click on the 'User Locking Policy' from the extended left panel. Enable the toggle button of 'Enable user locking policy'. Enable the toggle button of 'Remove locked users'. Select the suggested value from 'Remove users if the number of days after locking is more than' in the drop-down. Click the 'Save' button.
