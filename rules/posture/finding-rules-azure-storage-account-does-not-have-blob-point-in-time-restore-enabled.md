# Azure Storage Account Does Not Have Blob Point-in-Time Restore Enabled
Sev: Low
Type: Finding
Cat: (uncategorized)
Module: CSPM
Assets: AZURE_STORAGE_ACCOUNT
Clouds: AZURE
FID: 60001553
FType: Azure Storage account point-in-time restore (PITR) disabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/azure-storage-account-does-not-have-blob-point-in-time-restore-enabled

## Description

Blob point-in-time restore (PITR) lets you restore block blob data to an earlier state, providing continuous protection against accidental writes, deletes, corruption, or ransomware. Without PITR enabled, there is no built-in point-in-time recovery path for blob data, so an accidental or malicious change can result in irreversible data loss.
