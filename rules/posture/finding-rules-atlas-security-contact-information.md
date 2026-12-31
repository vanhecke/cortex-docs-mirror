# Atlas Security Contact Information
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MONGODB_ATLAS_ORGANIZATION
FID: 160001305
FType: Atlas Security Contact Information alerting is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/atlas-security-contact-information

## Description

The designated Atlas security contact will receive security-related notifications, including notifications from the MongoDB Security Team. Note that this contact point is for notifications only and is not authorized for security decisions or approvals. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Log into the application. Select an organization by clicking the dropdown menu in the upper left corner. Click on the 'Organization Settings' option from the bottom of the left side panel. Edit the 'Atlas Security Contact Information' to the suggested value.
