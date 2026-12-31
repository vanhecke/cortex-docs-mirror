# Reauthentication Settings
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: OKTA_INSTANCE
FID: 160000085
FType: Reauthentication Settings is not properly configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/reauthentication-settings

## Description

Specify when users are required to re-authenticate in order to edit their user settings. Recommended Value: At most [ 10 ]

## Remediation

Remediation Instructions: In the Admin Console, go to "Customizations" > "Others". In Others, set a reauthentication timeout.
