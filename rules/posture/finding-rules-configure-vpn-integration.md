# Configure VPN integration
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_365_TENANT
FID: 160000311
FType: VPN integration is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/configure-vpn-integration

## Description

Configure VPN integration, Improves security by integrating VPN with the O365 application for secure remote access. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Go to the Settings page. Configure the VPN radius accounting to enable VPN based detections.
