# Referrer Policy Directive
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: SALESFORCE_ORGANIZATION
FID: 160000167
FType: Referrer Policy Directive is not enforced
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/referrer-policy-directive

## Description

The HTTP referrer policy directive for pages served by Salesforce. The default is origin-when-cross-origin. If referrerPolicy is false, this value has no effect. Recommended Value: Should be one of these values: [ origin-when-cross-origin ], [ no-referrer ], [ no-referrer-when-downgrade ], [ origin ], [ same-origin ], [ strict-origin ], [ strict-origin-when-cross-origin ], [ unsafe-url ]

## Remediation

Remediation Instructions: From the Setup page search 'Session Settings' in the quick find box and go to it. Set the suggested value for the 'HTTP Referrer Policy'. Click 'save' at the bottom of the page.
