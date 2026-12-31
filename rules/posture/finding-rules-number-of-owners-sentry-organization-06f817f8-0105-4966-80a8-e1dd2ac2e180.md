# Number of Owners
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: SENTRY_ORGANIZATION
FID: 160000869
FType: Number of Owners is not reviewed
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/number-of-owners-sentry-organization-06f817f8-0105-4966-80a8-e1dd2ac2e180

## Description

Control how many users have an owner role and balance between providing adequate service while preventing excessive admin permissions. Recommended Value: At most [ 5 ]

## Remediation

Remediation Instructions: Log into the application. Navigate to settings in the left panel. Select 'Members' under the organization. Apply filter for Admin users and check Admin should not more than suggested value.
