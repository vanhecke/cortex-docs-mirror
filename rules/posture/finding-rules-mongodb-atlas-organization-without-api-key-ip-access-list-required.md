# MongoDB Atlas Organization Without API Key IP Access List Required
Sev: Low
Type: Finding
Cat: (uncategorized)
Module: DSPM
Assets: MONGODB_ATLAS_ORGANIZATION
FID: 80000040
FType: MongoDB Atlas organization does not require API key IP access list
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/mongodb-atlas-organization-without-api-key-ip-access-list-required

## Description

The MongoDB Atlas organization does not require an IP access list for API keys, so a leaked programmatic API key can be used from any network location to manage the organization's projects and clusters.
