# Capacity admins and contributors can add and remove additional workloads
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: POWER_BI_TENANT
FID: 160003138
FType: Capacity admins and contributors can add and remove additional workloads is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/capacity-admins-and-contributors-can-add-and-remove-additional-workloads

## Description

With this setting on, capacity admins can designate capacities as Fabric Copilot capacities. Copilot capacities are special capacity types that allow your organization to consolidate users' Copilot usage and billing on a single capacity. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Visit Power BI using this url - https://app.powerbi.com/ Navigate to settings page from right panel. Click on Admin portal Choose the Tenant settings tab. Click on the 'Capacity admins and contributors can add and remove additional workloads' under Additional Workloads Choose the toogle button according to the suggested recommended value .
