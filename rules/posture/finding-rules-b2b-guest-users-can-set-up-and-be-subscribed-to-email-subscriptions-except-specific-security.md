# B2B guest users can set up and be subscribed to email subscriptions - Except specific security groups
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: POWER_BI_TENANT
FID: 160003170
FType: B2B guest users can set up and be subscribed to email subscriptions - Except specific security groups is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/b2b-guest-users-can-set-up-and-be-subscribed-to-email-subscriptions-except-specific-security

## Description

Setting that allows you to disable certain features or permissions for specific security groups while enabling them for the rest of the organization. Recommended Value: Should be equal to [ false ]

## Remediation

Remediation Instructions: Visit Power BI using this url - https://app.powerbi.com/ Navigate to settings page from right panel. Click on Admin portal Choose the Tenant settings tab. Click on the 'B2B guest users can set up and be subscribed to email subscriptions' under Export and sharing settings Toggle the option as per the suggested recommended value.
