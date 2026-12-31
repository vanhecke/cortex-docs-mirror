# Single Sign-On
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: FEATUREOS_ORGANIZATION
FID: 160003061
FType: SSO is not enforced
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/single-sign-on-featureos-organization-a2c1ef10-56d6-41cc-b767-afb14d3c39e3

## Description

This setting allows enforcement of SSO so that all organization members must authenticate via an identity provider(IDP). Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Log into the application. Click on the 'Dashboard' gear icon on the top right corner. Click on the 'Organization Settings' under 'ORGANIZATION' section from the left panel. Navigate to the 'Advanced' tab. Configure SSO under 'Single Sign-On' section, and enable the toggle button for SSO under 'Authentication Methods' section.
