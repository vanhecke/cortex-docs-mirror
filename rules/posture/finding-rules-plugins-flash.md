# Plugins Flash
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: CISCO_DUO_INSTANCE
FID: 160000831
FType: Plugins Flash is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/plugins-flash

## Description

Detects the presence of Adobe Flash. Because Flash is deprecated and insecure, admins can warn or block users with Flash installed. Recommended Value: Should be equal to [ Block Flash ]

## Remediation

Remediation Instructions: Log in to the Cisco Admin Portal using your administrator credentials. Click on Policies in the navigation menu. Navigate to the Plugins section. Under Flash, select Block all versions to prevent users from using any version of the Flash plugin.
