# Custom Domain
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: SYNCPLICITY_ORGANIZATION
FID: 160002857
FType: Custom Domain is not required
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/custom-domain

## Description

The Custom Domain field requires administrators to specify a unique name for their URL. This URL will be used by your users to log into Syncplicity. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Log into the application. Click on 'Admin' in the top right corner. Click on 'Settings'. Click on 'Custom domain and single sign-on' from the Manage Settings Account configuration. Enter the domain. Click on the 'Save changes' button.
