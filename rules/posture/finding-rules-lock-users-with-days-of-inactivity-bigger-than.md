# Lock users with days of inactivity bigger than
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: CELONIS_INSTANCE
FID: 160003004
FType: Lock users with days of inactivity bigger than is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/lock-users-with-days-of-inactivity-bigger-than

## Description

This setting allows to define the number of days of inactivity after which the user should be locked out of the system. Recommended Value: Should be in range of [ 1 ] to [ 30 ]

## Remediation

Remediation Instructions: Log into the application. Navigate to and click on 'Admin & Settings' from the left panel. Click on the 'User Locking Policy' from the extended left panel. Enable the toggle button of 'Enable user locking policy'. Select the suggested value from the 'Lock users with days of inactivity bigger than' in the drop-down. Click the 'Save' button.
