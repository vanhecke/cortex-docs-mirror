# Data sent to Azure OpenAI can be stored outside your capacity's geographic region, compliance boundary, or national cloud instance
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: POWER_BI_TENANT
FID: 160003137
FType: Data sent to Azure OpenAI can be stored outside your capacity's geographic region, compliance boundary, or national cloud instance is not restricted
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/data-sent-to-azure-openai-can-be-stored-outside-your-capacity-s-geographic-region-compliance

## Description

With this setting on, capacity admins can designate capacities as Fabric Copilot capacities. Copilot capacities are special capacity types that allow your organization to consolidate users' Copilot usage and billing on a single capacity. Recommended Value: Should be equal to [ false ]

## Remediation

Remediation Instructions: Visit Power BI using this url - https://app.powerbi.com/ Navigate to settings page from right panel. Click on Admin portal Choose the Tenant settings tab. Click on the 'Data sent to Azure OpenAI can be stored outside your capacity's geographic region, compliance boundary, or national cloud instance' under Copilot and Azure OpenAI Service Choose the toogle button according to the suggested recommended value .
