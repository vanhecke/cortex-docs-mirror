# Apps with Access to Payment Data
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: SHOPIFY_INSTANCE
FID: 160002822
FType: Apps with Access to Payment Data is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/apps-with-access-to-payment-data

## Description

It falls under high-risk scope because it touches sensitive cardholder and transaction information. allow only business-critical apps to retain payment data access. Recommended Value: Should be equal to [ No apps with the 'read payment data' scope. ]

## Remediation

Remediation Instructions: Log into the application. Click on Settings at bottom left. Click on 'Apps & sales channels'. Click on 'Develop apps' Click on Created app and navigate to configuration Check Payment Scope for app as per recommandation
