# Apps without an Icon
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: SHOPIFY_INSTANCE
FID: 160002823
FType: Apps without an Icon is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/apps-without-an-icon

## Description

Detect Shopify apps installed on the store that do not present an icon/branding. Missing branding is a proxy for unvetted or custom apps that need ownership and scope review. Recommended Value: Should be equal to [ All the apps have icon. ]

## Remediation

Remediation Instructions: Log into the application. Click on Settings at bottom left. Click on 'Apps & sales channels'. Check App icon for all installed apps
