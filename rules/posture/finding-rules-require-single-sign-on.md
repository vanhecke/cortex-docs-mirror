# Require Single Sign-On
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: TEXTEXPANDER_ORGANIZATION
FID: 160003061
FType: SSO is not enforced
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/require-single-sign-on

## Description

This setting allows enforcement of SSO so that all organization members must be authenticated. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Log into the application. Click on 'MyOrganization' from the left panel. Click on the 'Single Sign-On' under MyOrganization. Enter the required details for configuring Single Sign-On. Select the suggested value 'Require Single Sign-On' for toggle button.
