# Enable clickjack protection for non-Setup Salesforce pages
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: SALESFORCE_ORGANIZATION
FID: 160000108
FType: Clickjack protection for non-Setup Salesforce pages is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/enable-clickjack-protection-for-non-setup-salesforce-pages

## Description

Protects against clickjack attacks on non-setup Salesforce pages. Clickjacking is also known as a user interface redress attack. Setup pages already include protection against clickjack attacks. (Setup pages are available from the Setup menu.) This setting is selected by default for all orgs. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: From the Setup page search 'Session Settings' in the quick find box and go to it. In the 'Clickjack Protection' section set the suggested value for the 'Enable clickjack protection for non-Setup Salesforce pages' check box. Click 'save' at the bottom of the page.
