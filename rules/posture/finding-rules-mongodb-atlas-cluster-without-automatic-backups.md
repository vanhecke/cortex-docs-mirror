# MongoDB Atlas Cluster Without Automatic Backups
Sev: Low
Type: Finding
Cat: (uncategorized)
Module: DSPM
Assets: MONGODB_ATLAS_CLUSTER
FID: 80000036
FType: MongoDB Atlas cluster without automatic backups
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/mongodb-atlas-cluster-without-automatic-backups

## Description

The MongoDB Atlas cluster does not have cloud backup enabled, meaning no automated snapshots are taken and the data cannot be restored after accidental deletion or corruption.
