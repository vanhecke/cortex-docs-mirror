# Allow employees to upload their own photos, regardless of other permissions
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: BAMBOOHR_INSTANCE
FID: 160002524
FType: Allow employees to upload their own photos, regardless of other permissions is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/allow-employees-to-upload-their-own-photos-regardless-of-other-permissions

## Description

This setting allows to upload photos, regardless of other permissions. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Log into the application. Click on the 'Settings' icon from the top right corner. Navigate to the 'Account' section. Click on 'General Settings' in the left panel. Select the suggested value for the 'Allow employees to upload their own photos, regardless of other permissions' checkbox. Click on the 'Save Changes' button.
