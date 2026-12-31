# Key Management
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: OKTA_INSTANCE
FID: 160000083
FType: Key Management is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/key-management

## Description

A private key signs the JSON Web Token, and a public key validates it on the customer side. This means that apps have access to authentication, either by having none at all, or limiting the number of services with private key access. Recommended Value: Should be equal to [ 0 ]

## Remediation

Remediation Instructions: In the Admin Console, go to Workflow. Click on "Key Management". Click on "Create New Key".
