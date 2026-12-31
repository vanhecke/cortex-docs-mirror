# Users with view permission can launch Explore
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: POWER_BI_TENANT
FID: 160003120
FType: Users with view permission can launch Explore is not restricted
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/users-with-view-permission-can-launch-explore

## Description

This setting allows people with view permission on a semantic model to launch Explore from that model and from items connected to it. Recommended Value: Should be equal to [ false ]

## Remediation

Remediation Instructions: Visit Power BI using this url - https://app.powerbi.com/ Navigate to settings page from right panel. Click on Admin portal Choose the Tenant settings tab. Click on the Allow 'Users with view permission can launch Explore' under Explore settings settings Choose the toogle button according to the suggested recommended value .
