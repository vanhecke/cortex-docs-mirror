# Users need to sign in again after a period of inactivity 'client
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: ZOOM_ACCOUNT
FID: 160002289
FType: Client session inactivity timeout is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/users-need-to-sign-in-again-after-a-period-of-inactivity-client

## Description

Set period for inactivity on Zoom client (minutes). Recommended Value: Should be one of these values: [ 5 ], [ 10 ], [ 15 ], [ 30 ]

## Remediation

Remediation Instructions: From the profile page expand the 'Advanced' section of side navigation panel. Click 'Security' from the expanded section. In the security section check the box for 'Set period for inactivity on Zoom client (minutes)'. Set the value of the drop down next to the setting to 30 or less.
