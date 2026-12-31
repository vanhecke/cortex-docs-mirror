# API and mobile app access
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: BUSINESSMAP_INSTANCE
FID: 160002565
FType: API and mobile app access is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/api-and-mobile-app-access

## Description

It enables Account Owners and users with the necessary admin privileges to manage which users can and cannot access the API and the Businessmap mobile application. You can grant API and mobile app access to everyone, Account Owners only, or select specific users. Recommended Value: Should be equal to [ Everyone ]

## Remediation

Remediation Instructions: Log into the application. Click on the 'Gear icon' on top right corner. Navigate and click on 'Security & Audit' section. Navigate to the 'API and mobile app access' section. Toggle the 'API and mobile app access' to the suggested value.
