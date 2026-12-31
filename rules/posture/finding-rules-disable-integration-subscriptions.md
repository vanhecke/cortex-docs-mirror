# Disable Integration Subscriptions
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: WORKDAY_TENANT
FID: 160002219
FType: Integration Subscriptions is not disabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/disable-integration-subscriptions

## Description

Disables integration subscription notifications for all integration systems in your tenant. Recommended Value: Should be equal to [ false ]

## Remediation

Remediation Instructions: Log into the application. With the search bar in the top right corner, search for "Edit Tenant Setup - Integrations". Go to "Disable Integration Subscriptions" select the suitable option Click on "OK" button at the bottom
