# Maximize Reset Password Verification Delay Duration
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: SERVICENOW_INSTANCE
FID: 160001852
FType: Maximize Reset Password Verification Delay Duration is not restricted
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/maximize-reset-password-verification-delay-duration

## Description

Delay, in milliseconds, between identification or verification processing. This delay limits the ability of a hacker to attempt to guess users identification or verification details, by using automation tools ("bots"). Recommended Value: At least [ 1000 ]

## Remediation

Remediation Instructions: Use the Navigation Filter (All > Filter) to filter on 'sys_properties.list'. Use the search field to locate the property named 'password_reset.verification.delay'. If the property is defined, it will appear in the search results. Click the property in the search results to edit its value. Otherwise, click 'New' to define the property. Enter the suggested value shown above. If the property was already defined, click 'Update'. If you are defining the property, click 'Submit'.
