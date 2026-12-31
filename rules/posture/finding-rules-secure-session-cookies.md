# Secure Session Cookies
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: SERVICENOW_INSTANCE
FID: 160001791
FType: Secure Session Cookies is not enforced
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/secure-session-cookies

## Description

Enforces strict session cookie validation and ensure that once validated, a new cookie is generated and returned to the browser. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Navigate to 'System Security' from the home page, then click 'High Security Properties' Select the suggested value from the 'Enable secure session cookies: Enable additional cookie security' check box. Click the 'Save' button at the bottom of the section.
