# Multi-Factor Authentication
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: VMWARE_ORGANIZATION
FID: 160002738
FType: Two-Factor Authentication is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/multi-factor-authentication-vmware-organization-372e7fac-5596-4a13-beb0-e1372085030a

## Description

This setting enforces multi-factor authentication for all members of the Organization during login. This will add an extra layer of security to the user's account. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Log into the application. Click on 'profile name' at the top right corner. Click on 'change organization'. Select the 'organization' from the dropdown. Click on 'Organization' from the left side menu. Click on 'Authentication Policy' under the 'Organization' menu. Toggle the 'MFA for console authentication' as per the suggested value.
