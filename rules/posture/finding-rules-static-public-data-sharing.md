# Static Public Data Sharing
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: DATADOG_TENANT
FID: 160000202
FType: Static Public Data Sharing is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/static-public-data-sharing

## Description

This setting allows the user to share a snapshot of the widget with the public via copy/paste. Recommended Value: Should be equal to [ false ]

## Remediation

Remediation Instructions: Log into the application. Click on 'Profile Icon' from the bottom left corner. Click on the 'Organization Settings' sub-menu. Navigate to the 'SECURITY' section from the extended left panel. Click on the 'Public Sharing' sub-menu. Click on the 'Settings' tab. Toggle the 'Static Public Data Sharing' to the suggested value. Click the 'button' on the pop-up screen as per the suggested value.
