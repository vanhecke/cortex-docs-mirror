# MongoDB Atlas Organization Without MFA Required
Sev: Low
Type: Finding
Cat: (uncategorized)
Module: DSPM
Assets: MONGODB_ATLAS_ORGANIZATION
FID: 80000039
FType: MongoDB Atlas organization does not require MFA
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/mongodb-atlas-organization-without-mfa-required

## Description

The MongoDB Atlas organization does not require multi-factor authentication, allowing members to sign in with a password alone and leaving every project and cluster in the organization exposed to credential theft.
