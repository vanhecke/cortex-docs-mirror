# Idle timeout duration for standard authentication
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: ASANA_WORKSPACE
FID: 160000657
FType: Idle timeout duration for standard authentication is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/idle-timeout-duration-for-standard-authentication

## Description

Ask users to login in again after being idle for a specific duration. Recommended Value: Should be equal to [ 1 Days ]

## Remediation

Remediation Instructions: Login to 'Asana' application. Click on dropdown near 'profile' icon. Click on 'Admin console'. From Left menu navigate to 'Security'. Click on 'Idle management'. Check for 'Idle duration'.
