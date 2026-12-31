# Enable Automatic Deferrals
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: AUTOMOX_ORGANIZATION
FID: 160002996
FType: Automatic Deferrals is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/enable-automatic-deferrals

## Description

Deferrals allow end-users to postpone a patch installation for a limited time. If enabled, when the install notification pops up, the user is given options like “Install Now” or “Defer 1 hour/4 hours/etc. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Login to 'Automox' application Click on 'Automate' dropdown on top menu Click on 'Policies' Edit or Add policy Navigate to 'Deferral Settings' Select recommended option for setting for 'Enable Automatic Deferrals'
