# Ensure that Sways cannot be shared with people outside of your organization
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_365_TENANT
FID: 160000634
FType: Sways cannot be shared with people outside of your organization is not ensured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/ensure-that-sways-cannot-be-shared-with-people-outside-of-your-organization

## Description

Ensure that Sways cannot be shared with people outside of your organization to restrict the sharing of Sway presentations, keeping proprietary information within the organization. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: To ensure Sways cannot be viewed outside of your organization: Navigate to Microsoft 365 admin center https://admin.microsoft.com. Click to expand Settings then select Org settings. Under Services select Sway and block Let people in your organization share their sways with people outside your organization. Click Save.
