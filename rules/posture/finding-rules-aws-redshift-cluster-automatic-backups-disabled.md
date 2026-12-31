# AWS Redshift Cluster Automatic Backups Disabled
Sev: Low
Type: Finding
Cat: (uncategorized)
Module: CSPM
Assets: REDSHIFT_CLUSTER
Clouds: AWS
FID: 60001554
FType: Data asset without automatic backups
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/aws-redshift-cluster-automatic-backups-disabled

## Description

Automated snapshots provide continuous backup protection for AWS Redshift clusters, enabling point-in-time recovery of cluster data. When the automated snapshot retention period is set to 0, automated backups are disabled. Disabling automated snapshots is only possible on legacy dc2 and ds2 node types. Without automated backups, the cluster data cannot be recovered in the event of accidental deletion, corruption, or a ransomware attack.
