# Single sign-on
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: DROPBOX_TEAM
FID: 160000903
FType: Sign-in from a high-risk country is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/single-sign-on-dropbox-team-308a26c6-4abd-4206-8d5d-3f56fb0eb434

## Description

This setting allows enforcement of Single Sign-On so that all organization members must authenticate via an identity provider (IdP). Recommended Value: Should be equal to [ Required ]

## Remediation

Remediation Instructions: Log into the dropbox application. Click on 'Admin console' menu from left menu bar. Click on 'Settings' menu from left menu bar. Click on 'Single sign-on' option under 'Authentication' section. Select suggested value for 'Single sign-on' dropdown. Click on 'Save' button.
