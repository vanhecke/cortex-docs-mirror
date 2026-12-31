# Single Sign-on
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: CELONIS_INSTANCE
FID: 160003061
FType: SSO is not enforced
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/single-sign-on-celonis-instance-0b62904c-0290-4de7-a97c-af4f106112f5

## Description

This setting allows to enforce of SSO so that all organization members must authenticate via an identity provider (IdP). Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Log into the application. Navigate to and click on 'Admin & Settings' from the left panel. Click on the key icon of 'Single Sign-On' from the extended left panel. Click on the ' Add SSO Provider ' button at the top right corner. Select the suggested value for 'Add SSP Provider'. Enter the required details. Click on the 'Save' button.
