# Automatic guest removal
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: ASANA_WORKSPACE
FID: 160000660
FType: Automatic guest removal is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/automatic-guest-removal

## Description

This setting can automatically remove guests from your organization who haven't been active on Asana. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Login to 'Asana' application. Click on dropdown near 'profile' icon. Click on 'Admin console'. From Left menu navigate to 'Security'. Click on 'Guest settings'. Check for 'Automatic guest removal'.
