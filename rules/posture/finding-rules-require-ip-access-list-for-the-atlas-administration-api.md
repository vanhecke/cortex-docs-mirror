# Require IP Access List for the Atlas Administration API
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MONGODB_ATLAS_ORGANIZATION
FID: 160001302
FType: IP Access List for the Atlas Administration API is not required
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/require-ip-access-list-for-the-atlas-administration-api

## Description

This will force the organization's Atlas Administration API operations to originate from an IP Address added to the Access List by the API Key. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Log into the application. Select an organization by clicking the dropdown menu in the upper left corner. Click on the 'Organization Settings' option from the bottom of the left side panel. Toggle the 'Require IP Access List for the Atlas Administration API' to the suggested value.
