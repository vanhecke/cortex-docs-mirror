# Configure an Identity Provider
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MONGODB_ATLAS_ORGANIZATION
FID: 160001307
FType: Identity Provider is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/configure-an-identity-provider

## Description

Ensure that all users for your organization(s) authenticate through your trusted Identity Provider. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Log into the application. Select an organization by clicking the dropdown menu in the upper left corner. Click on the 'Identity & Access' option from the left side panel. Click on 'Federation' option. Click on 'Open Federation Management App'. On the new Federation page, configure identity provider under the 'Identity Providers' section as per the suggested value.
