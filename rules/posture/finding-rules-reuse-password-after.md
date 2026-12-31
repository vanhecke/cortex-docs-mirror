# Reuse password after
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: SUMOLOGIC_INSTANCE
FID: 160002093
FType: Reuse password after prevention is not enforced
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/reuse-password-after

## Description

Specify the number of times a password must be changed before a password can be reused. Recommended Value: Should be one of these values: [ 10 Changes ], [ 11 Changes ], [ 12 Changes ]

## Remediation

Remediation Instructions: Log into the application. Navigate to the 'Administration' option from the left panel. Navigate to on 'Account Security Settings'. Click on the 'Password Policy' tab. Select the suggested value from the 'Reuse password after' dropdown list. Scroll down and click on the 'Update' button.
