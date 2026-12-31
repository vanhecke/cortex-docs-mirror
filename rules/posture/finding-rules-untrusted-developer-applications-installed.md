# Untrusted Developer Applications Installed
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: SHOPIFY_INSTANCE
FID: 160002826
FType: Untrusted Developer Applications Installed is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/untrusted-developer-applications-installed

## Description

Detect Shopify apps installed from untrusted or unverified developers. Untrusted apps may contain insecure code, unclear data handling, or excessive scopes, increasing data exposure and supply-chain risk. Recommended Value: Should be equal to [ There are no apps installed from untrusted developers ]

## Remediation

Remediation Instructions: Log into the application. Click on Settings at bottom left. Click on 'Apps & sales channels'. Manage Untrusted Developer Applications Installed as per recommandation.
