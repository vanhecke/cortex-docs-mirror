# User Locking Policy
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: CELONIS_INSTANCE
FID: 160003003
FType: User Locking Policy is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/user-locking-policy

## Description

This setting de-activates and locks the user once the selected period expires to access the application. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Log into the application. Navigate to and click on 'Admin & Settings' from the left panel. Click on the 'User Locking Policy' from the extended left panel. Toggle the 'Enable user locking policy' to the suggested value. Click the 'Save' button.
