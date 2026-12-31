# Show sign in with Google button
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: DOCHUB_ORGANIZATION
FID: 160002618
FType: Show sign in with Google button is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/show-sign-in-with-google-button

## Description

This setting enables to show login with a google button on the login page. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Log into the application. Select your organization under 'ORGANIZATIONS' section from left panel. Click on 'Settings' from the left panel. Click on 'Security' from the left menu. Navigate to the 'Options' for the Authentication setting. Select the suggested value against the 'Show sign in with Google button'. Click the 'Save Changes' button.
