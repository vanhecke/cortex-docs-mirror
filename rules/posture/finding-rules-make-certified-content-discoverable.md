# Make certified content discoverable
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: POWER_BI_TENANT
FID: 160003148
FType: Make certified content discoverable is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/make-certified-content-discoverable

## Description

Allow users in the org who can certify content to make content they certify discoverable by users who don't have access to it. Recommended Value: Should be equal to [ false ]

## Remediation

Remediation Instructions: Visit Power BI using this url - https://app.powerbi.com/ Navigate to settings page from right panel. Click on Admin portal Choose the Tenant settings tab. Click on the 'Make certified content discoverable' under Discovery settings Toggle to the suggested recommended value.
