# Maximum number of hours an app can be in progress
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: SALESFORCE_ORGANIZATION
FID: 160000189
FType: Maximum number of hours an app can be in progress is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/maximum-number-of-hours-an-app-can-be-in-progress

## Description

Specify the Maximum Number of Hours an Analytics App can be InProgress. Recommended Value: Should be equal to [ 24 ]

## Remediation

Remediation Instructions: Go to Salesforce Setup, search for Analytics, and select Settings. Enter a larger value in the Maximum number of hours an app can be in progress field.
