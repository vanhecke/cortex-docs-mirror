# Require data to be wiped whenever a Device is removed from a User's Account
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: SYNCPLICITY_ORGANIZATION
FID: 160002830
FType: Data to be wiped whenever a Device is removed from a User's Account is not required
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/require-data-to-be-wiped-whenever-a-device-is-removed-from-a-user-s-account

## Description

This policy is used to enforce a wipe when a device or cloud app is removed from a user's account. Recommended Value: Should be equal to [ Any device removed by a user will have a remote wipe performed on it ]

## Remediation

Remediation Instructions: Log into the application. Click on 'Admin' in the top right corner. Click on 'Policies'. Click on the 'Policy Sets' tab. Click on the policy set name from the list. Expand the 'Security' section under policies. Click on the 'Remote Wipe' to expand. Navigate to the 'Require data to be wiped whenever a Device is removed from a User's Account'. Select the suggested value from the options listed. Click on the 'Save' button.
