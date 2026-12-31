# Enable Cache And Autocomplete on user's browser
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: SALESFORCE_ORGANIZATION
FID: 160000153
FType: Cache And Autocomplete on user's browser is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/enable-cache-and-autocomplete-on-user-s-browser

## Description

Indicates whether the user's browser is allowed to store usernames and auto-fill the User Name field on the login page (true) or not (false). Recommended Value: Should be equal to [ false ]

## Remediation

Remediation Instructions: From the Setup page search 'Session Settings' in the quick find box and go to it. In the 'Caching' section set the suggested value for the 'Enable caching and autocomplete on login page' check box. Click 'save' at the bottom of the page.
