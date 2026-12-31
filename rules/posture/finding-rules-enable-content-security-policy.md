# Enable Content Security Policy
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: SALESFORCE_ORGANIZATION
FID: 160000118
FType: Content Security Policy is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/enable-content-security-policy

## Description

The Lightning Component framework already uses Content Security Policy (CSP), the W3C standard to control the source of content that can be loaded on a page. The “Enable Stricter Content Security Policy” setting additionally prohibits the use of unsafe-inline for script-src to mitigate the risk of cross-site scripting attacks. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: From the Setup page search 'Session Settings' in the quick find box and go to it. In the 'Content Security Policy protection' section set the suggested value for the 'Enable Stricter Content Security Policy' check box. Click 'save' at the bottom of the page.
