# Snowflake Account Allows External Stage Operations Without Storage Integration
Sev: Low
Type: Finding
Cat: (uncategorized)
Module: DSPM
FID: 80000008
FType: Snowflake account allows external stage operations without storage integration
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/snowflake-account-allows-external-stage-operations-without-storage-integration

## Description

This Snowflake account does not require storage integrations for external stages, allowing stages that use embedded credentials.
