# Application that can read customer data
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: SHOPIFY_INSTANCE
FID: 160002820
FType: Application that can read customer data is not restricted
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/application-that-can-read-customer-data

## Description

Permissions control what types of information from your store an app can access or modify for the functions it performs. Recommended Value: Should be equal to [ No apps with the 'read customer data' scope. ]

## Remediation

Remediation Instructions: Log into the application. Click on Settings at bottom left. Click on 'Apps & sales channels'. Click on 'Develop apps' Click on Created app and navigate to configuration Check Customer read Scope for app as per recommandation
