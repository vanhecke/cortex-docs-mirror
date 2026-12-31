# Enable Content Delivery Network
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: WORKDAY_TENANT
FID: 160002197
FType: Content Delivery Network is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/enable-content-delivery-network

## Description

Select to enable the Content Delivery Network (CDN) to cache Workday data locally on servers nearer to your users. The CDN can improve web performance for offices located in low-bandwidth areas or far from Workday data centers. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Log into the application. With the search bar in the top right corner, search for Edit tenant setup - system. Go to "Force printed PDFs to download" select the suitable option Click on "OK" button at the bottom
