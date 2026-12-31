# Allow connections to featured tables - Apply to
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: POWER_BI_TENANT
FID: 160003173
FType: Allow connections to featured tables - Apply to is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/allow-connections-to-featured-tables-apply-to

## Description

This setting allows connections to featured tables: 'Entire organization': Enables the setting for all users in your tenant(s). 'Specific security groups': Enables or blocks this settings only for certain user groups, giving you more precise control. Recommended Value: Should be equal to [ Specific security groups ]

## Remediation

Remediation Instructions: Visit Power BI using this url - https://app.powerbi.com/ Navigate to settings page from right panel. Click on Admin portal Choose the Tenant settings tab. Click on the 'Allow connections to featured tables' under Export and sharing settings Toggle to the suggested recommended value.
