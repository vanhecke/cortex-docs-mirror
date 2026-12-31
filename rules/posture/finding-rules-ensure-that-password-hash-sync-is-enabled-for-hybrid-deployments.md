# Ensure that password hash sync is enabled for hybrid deployments
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_365_TENANT
FID: 160000480
FType: Password hash sync is enabled for hybrid deployments is not ensured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/ensure-that-password-hash-sync-is-enabled-for-hybrid-deployments

## Description

Enable password hash sync for hybrid deployments to ensure consistent password management. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: To use password hash synchronization in your organization, you need to install Microsoft Entra ID Connect and configure directory synchronization between your on-premises Active Directory instance and your Microsoft Entra ID instance. The "Enable password hash synchronization" documentation explains password hash synchronization and how to enable it.
