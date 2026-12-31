# Authentication context
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_ENTRAID_TENANT
FID: 160001312
FType: Authentication context is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/authentication-context

## Description

Authentication context is used to secure application data and actions in apps like SharePoint and Microsoft Cloud App Security. The list of recommended configurations provides an overview of all the actions that are required. After configuring these settings, apply authentication contexts to cloud apps, SharePoint sites, and other resources. Recommended Value: At least [ 1 ]

## Remediation

Remediation Instructions: Log into the application. Click on 'Microsoft Entra ID' under 'Azure Services'. Click on 'Enterprise applications' from left menu. Click on 'Conditional Access' from left menu. Click on 'Authentication context' from left menu. Click on 'Authentication context' tab. Manage 'Authentication context' as per suggested value.
