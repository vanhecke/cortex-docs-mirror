# Re-authenticate after
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: SHAREFILE_ACCOUNT
FID: 160002803
FType: Re-authenticate after is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/re-authenticate-after

## Description

This setting Determines how long a user's authentication token lasts. Recommended Value: Should be one of these values: [ 1 day ], [ 7 days ], [ 30 days ], [ 60 days ], [ 90 days ]

## Remediation

Remediation Instructions: Log into the application. Click on the gear icon of 'Setting' from the left panel. Click on 'Admin Settings'. Click on the 'Security' option from the extended left panel. Click on 'Login & Security Policy'. Navigate to 'Authentication'. Select the suggested value from the 'Re-authenticate after' dropdown. Click on the 'Save' button.
