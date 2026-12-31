# Set Minimal Password Length
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: SERVICENOW_INSTANCE
FID: 160001686
FType: Minimum Password Length is not enforced
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/set-minimal-password-length

## Description

The property set.password.length defines the minimum required length for the user's password. The property is used in evaluating password compliance against the current password policy. It accepts a numeric value with a minimum recommended value of 12. Using a shorter password length could lead to compliance failure against best practice regulations and the use of weak passwords against password recovery attacks such as dictionary based . Recommended Value: Should be equal to [ 12 ]

## Remediation

Remediation Instructions: Use the Navigation Filter (All > Filter) to filter on 'sys_properties.list'. Use the search field to locate the property named 'set.password.length'. If the property is defined, it will appear in the search results. Click the property in the search results to edit its value. Otherwise, click 'New' to define the property. Enter the suggested value shown above. If the property was already defined, click 'Update'. If you are defining the property, click 'Submit'.
