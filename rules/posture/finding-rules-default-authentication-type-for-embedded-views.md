# Default Authentication Type for Embedded Views
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: TABLEAU_SITE
FID: 160002107
FType: Default Authentication Type for Embedded Views is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/default-authentication-type-for-embedded-views

## Description

These authentication protocols apply when the user accesses the view on Tableau directly. Recommended Value: Should be equal to [ SAML ]

## Remediation

Remediation Instructions: Log into the application. Click on the 'Settings' gear icon from the left panel. Click on the 'Authentication' tab. Navigate to the 'Default Authentication Type for Embedded Views' section. Select the suggested value from the options listed.
