# Number of Global admins
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: ENVOY_ORGANIZATION
FID: 160002626
FType: Number of Global admins is not reviewed
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/number-of-global-admins

## Description

This setting allows the user to view/manage the global admins in the application. Recommended Value: At most [ 5 ]

## Remediation

Remediation Instructions: Log into the application. Click on the 'Manage' from the left panel. Click on the 'Admins' sub-menu. Manage the roles as per the suggested value.
