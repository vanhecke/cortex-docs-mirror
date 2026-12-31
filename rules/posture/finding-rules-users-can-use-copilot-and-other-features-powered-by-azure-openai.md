# Users can use Copilot and other features powered by Azure OpenAI
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: POWER_BI_TENANT
FID: 160003133
FType: Users can use Copilot and other features powered by Azure OpenAI is not restricted
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/users-can-use-copilot-and-other-features-powered-by-azure-openai

## Description

When this setting is enabled, users can access the features powered by Azure OpenAI, including Copilot. This setting can be managed at both the tenant and the capacity levels. Recommended Value: Should be equal to [ false ]

## Remediation

Remediation Instructions: Visit Power BI using this url - https://app.powerbi.com/ Navigate to settings page from right panel. Click on Admin portal Choose the Tenant settings tab. Click on the 'Users can use Copilot and other features powered by Azure OpenAI' under Copilot and Azure OpenAI Service Choose the toogle button according to the suggested recommended value .
