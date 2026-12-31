# Users locked out after multiple failed attempts within time frame
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: SUMOLOGIC_INSTANCE
FID: 160002082
FType: Users locked out after multiple failed attempts within time frame is not enforced
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/users-locked-out-after-multiple-failed-attempts-within-time-frame

## Description

The amount of time the multiple incorrect password must be entered in before the user is locked out. Recommended Value: At most [ 10 ]

## Remediation

Remediation Instructions: Log into the application. Click on the 'Administration' from the left panel. Click on 'Security' under 'Administration'. Navigate to the 'Password Policy' tab. Select the suggested values for the 'Failed Login Time Window Minutes' dropdown under 'User locked out after'. Click on the 'Update' button.
