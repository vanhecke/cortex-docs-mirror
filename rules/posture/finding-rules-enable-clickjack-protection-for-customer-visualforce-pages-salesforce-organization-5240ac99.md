# Enable clickjack protection for customer Visualforce pages with standard headers
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: SALESFORCE_ORGANIZATION
FID: 160000098
FType: Clickjack protection for customer Visualforce pages with standard headers is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/enable-clickjack-protection-for-customer-visualforce-pages-salesforce-organization-5240ac99

## Description

Protects against clickjack attacks on your Visualforce pages with headers enabled. Clickjacking is also known as a user interface redress attack. Warning, if you use custom Visualforce pages within a frame or iframe, you sometimes see a blank page or the page displays without the frame. For example, Visualforce pages in a page layout don't function when clickjack protection is on. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: From the Setup page search 'Session Settings' in the quick find box and go to it. In the 'Clickjack Protection' section set the suggested value for the 'Enable clickjack protection for customer Visualforce pages with standard headers' check box. Click 'save' at the bottom of the page.
