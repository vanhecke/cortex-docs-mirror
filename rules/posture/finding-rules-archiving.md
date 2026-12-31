# Archiving
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: DATADOG_TENANT
FID: 160000248
FType: Archiving is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/archiving

## Description

Store events in archive. Select from Amazon S3, Google Cloud Storage, or Azure Storage. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Navigate to Organization settings. Under Compliance Click on Audit Trail Settings. Click on New Archive next to Archiving. Select Archive Type and Configure your Bucket settings. Click Confirm.
