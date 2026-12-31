# Users need to sign in again after a period of inactivity web
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: ZOOM_ACCOUNT
FID: 160002288
FType: Users need to sign in again after a period of inactivity web is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/users-need-to-sign-in-again-after-a-period-of-inactivity-web

## Description

Set period for inactivity on the web (minutes). Recommended Value: Should be one of these values: [ 30 ], [ 20 ], [ 15 ], [ 10 ]

## Remediation

Remediation Instructions: From the profile page expand the 'Advanced' section of side navigation panel. Click 'Security' from the expanded section. In the security section check the box for 'Set period for inactivity on the web (minutes)'. Set the value of the drop down next to the setting to 30 or less.
