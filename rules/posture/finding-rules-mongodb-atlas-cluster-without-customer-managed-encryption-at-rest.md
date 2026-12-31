# MongoDB Atlas Cluster Without Customer-Managed Encryption at Rest
Sev: Low
Type: Finding
Cat: (uncategorized)
Module: DSPM
Assets: MONGODB_ATLAS_CLUSTER
FID: 80000038
FType: MongoDB Atlas cluster without customer-managed encryption at rest
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/mongodb-atlas-cluster-without-customer-managed-encryption-at-rest

## Description

The MongoDB Atlas cluster is not configured with a customer-managed encryption key, so the data at rest is protected only by the provider-managed default key and the organization cannot independently control or revoke access to it.
