# Number of days before removing inactive guests
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: ASANA_WORKSPACE
FID: 160000661
FType: Number of days before removing inactive guests is not reviewed
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/number-of-days-before-removing-inactive-guests

## Description

This setting can automatically remove guests from your organization who haven't been active on Asana. Recommended Value: Should be one of these values: [ 15 Days ], [ 30 Days ]

## Remediation

Remediation Instructions: Login to 'Asana' application. Click on dropdown near 'profile' icon. Click on 'Admin console'. From Left menu navigate to 'Security'. Click on 'Guest settings'. Check for Setting 'remove inactive guests after'.
