# Enable CSP on Email
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: SALESFORCE_ORGANIZATION
FID: 160000152
FType: CSP on Email is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/enable-csp-on-email

## Description

Indicates whether a content sniffing protection is enabled to prevent the browser from loading scripts disguised as other file types when your users access external content and websites from Salesforce. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: From the Setup page search 'Session Settings' in the quick find box and go to it. In the 'Content Sniffing protection' section set the suggested value for the 'Enable Content Sniffing protection' check box. Click 'save' at the bottom of the page.
