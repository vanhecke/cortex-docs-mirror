# Extend M365 sensitivity labeling to assets in Microsoft Purview data map
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_365_TENANT
FID: 160000477
FType: Extend M365 sensitivity labeling to assets in Microsoft Purview data map is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/extend-m365-sensitivity-labeling-to-assets-in-microsoft-purview-data-map

## Description

Extend M365 sensitivity labeling to assets in Microsoft Purview data map to manage and protect sensitive information. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: In the Microsoft Purview compliance portal, navigate to the Information Protection page. If you've recently provisioned your subscription for Information Protection, it may take a few hours for the Information Protection page to display. In the Microsoft Purview data map area, turn on Extend labeling to assets and then select Yes in the confirmation dialog that appears.
