# Days to notify users before locking
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: CELONIS_INSTANCE
FID: 160003005
FType: Days to notify users before locking notification is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/days-to-notify-users-before-locking

## Description

This setting will trigger Email notifications to users before locking them out for inactivity. Recommended Value: Should be in range of [ 1 ] to [ 30 ]

## Remediation

Remediation Instructions: Log into the application. Navigate to and click on 'Admin & Settings' from the left panel. Click on the 'User Locking Policy' from the extended left panel. Enable the toggle button of 'Enable user locking policy'. Select the checkbox next to 'Days to notify users before locking'. Select the suggested value from 'Days to notify users before locking' in the dropdown. Click the 'Save' button.
