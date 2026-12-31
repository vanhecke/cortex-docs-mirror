# User Status Inactivity Timer
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: GOTOMEETING_ORGANIZATION
FID: 160002650
FType: User Status Inactivity Timer is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/user-status-inactivity-timer

## Description

The user's status will change to inactive after a selected number of days without signing into their account. Recommended Value: Should be equal to [ 30 days ]

## Remediation

Remediation Instructions: Log into the application. Navigate to the 'Admin Center'. Click on the 'Go to Admin Center'. Click on 'Admin Setting' from the left panel. Navigate to 'Company Setup'. Click on 'EDIT' in front of 'USER STATUS INACTIVITY TIMER'. Select the suggested value for the 'Users will show as inactive after the period of' dropdown.
