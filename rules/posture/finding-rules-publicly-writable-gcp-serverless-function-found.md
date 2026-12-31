# Publicly writable GCP serverless function found
Sev: Low
Type: Finding
Cat: IDENTITY
Module: CIEM
Assets: GOOGLE_CLOUD_FUNCTION; GOOGLE_CLOUD_RUN_SERVICE
Clouds: GCP
FID: 40000052
FType: Publicly writable GCP serverless function found
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/publicly-writable-gcp-serverless-function-found

## Description

This serverless function has an IAM policy and network configurations which allow Write Access by Everyone
