# Anti-CSRF Token
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: SERVICENOW_INSTANCE
FID: 160001792
FType: Anti-CSRF Token is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/anti-csrf-token

## Description

Ensures the use of a secure token to identify and validates incoming requests, which in turn are used to prevent these attacks. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Navigate to 'System Security' from the home page, then click 'High Security Properties' Select the suggested value from the 'Enable usage of a secure token to identify and validate incoming requests' check box. Click the 'Save' button at the bottom of the section.
