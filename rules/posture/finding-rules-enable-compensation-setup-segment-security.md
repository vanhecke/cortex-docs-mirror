# Enable Compensation Setup Segment Security
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: WORKDAY_TENANT
FID: 160002232
FType: Compensation Setup Segment Security is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/enable-compensation-setup-segment-security

## Description

Enables you to divide access to compensation setup data among multiple Compensation Partners. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Log into the application. With the search bar in the top right corner, search for "Edit Tenant Setup - HCM". Go to "Enable Compensation Setup Segment Security" select the suitable option Click on "OK" button at the bottom
