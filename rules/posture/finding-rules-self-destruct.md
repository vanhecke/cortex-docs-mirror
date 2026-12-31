# Self Destruct
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: SHAREFILE_ACCOUNT
FID: 160002805
FType: Self Destruct is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/self-destruct

## Description

When self-destruct is triggered on a device, users with mobile push notifications enabled might receive a piece of information referencing a Poison Pill activation. Recommended Value: Should be one of these values: [ 60 days ], [ 90 days ]

## Remediation

Remediation Instructions: Log into the application. Click on the gear icon of 'Setting' from the left panel. Click on 'Admin Settings'. Click on the 'Security' option from the extended left panel. Click on 'Configure Device Security'. Navigate to 'Custom'. Select the suggested value from the 'Accounts are automatically removed' dropdown. Click on 'Save' button.
