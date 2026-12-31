# Registration
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: YOUTRACK_INSTANCE
FID: 160002928
FType: Registration is not restricted
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/registration

## Description

This setting allows the creation of accounts for users who register themselves in YouTrack. If this option is disabled, only users with existing YouTrack accounts can log in. Recommended Value: Should be equal to [ false ]

## Remediation

Remediation Instructions: Log into the application. Click on the 'Administration' icon in the top right corner. Click on 'Access Management'. Click on 'Auth modules'. Select and click on the 'Hub' link from Auth modules list. Toggle 'Registration' to the suggested value.
