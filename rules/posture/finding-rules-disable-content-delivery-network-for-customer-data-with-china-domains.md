# Disable Content Delivery Network for Customer Data with China Domains
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: WORKDAY_TENANT
FID: 160002198
FType: Content Delivery Network for Customer Data with China Domains is not disabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/disable-content-delivery-network-for-customer-data-with-china-domains

## Description

This feature allows organizations to control how Workday handles data related to Chinese domains when using Content Delivery Networks (CDNs). By disabling the CDN for customer data associated with Chinese domains, companies can ensure that this specific data is not distributed through the global CDN infrastructure. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Log into the application. With the search bar in the top right corner, search for Edit tenant setup - system. Go to "Disable Content Delivery Network for Customer Data with China Domains" select the suitable option Click on "OK" button at the bottom
