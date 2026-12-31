# Snowflake Account Without Automatic Backups
Sev: Low
Type: Finding
Cat: (uncategorized)
Module: DSPM
FID: 80000010
FType: Snowflake account without automatic backups
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/snowflake-account-without-automatic-backups

## Description

This Snowflake account does not enforce a minimum data retention period, so dropped or modified data may not be recoverable.
