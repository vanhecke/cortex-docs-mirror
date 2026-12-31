# User Session Timeout
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: SUMOLOGIC_INSTANCE
FID: 160002930
FType: Session Timeout is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/user-session-timeout

## Description

Set the maximum web session timeout users can configure within their user preferences. Users' preferences will only be updated to match this value if their current choice is higher. Recommended Value: Should be one of these values: [ 5 Minutes ], [ 15 Minutes ], [ 30 Minutes ]

## Remediation

Remediation Instructions: Log into the application. Click on the 'Administration' from the left panel. Click on 'Security' under 'Administration'. Navigate to the 'Policies' tab. Select the suggested value from 'User Session Timeout' dropdown list.
