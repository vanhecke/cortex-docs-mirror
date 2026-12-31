# Restricted or confidential data stored within the app is encrypted to prevent data leakage
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: SSPM
Assets: BOX_ORGANIZATION; MICROSOFT_365_TENANT; MICROSOFT_OUTLOOK_TENANT; MONGODB_ATLAS_ORGANIZATION; OKTA_INSTANCE; SNOWFLAKE_ACCOUNT; ZOOM_ACCOUNT
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/restricted-or-confidential-data-stored-within-the-app-is-encrypted-to-prevent-data-leakage

## Description

Use strong cryptographic algorithms to encrypt all confidential or restricted data stored in the app to prevent data leakage.

## Remediation

Box: Box Organization - Please follow steps below to remediate violation for : Save To device only if encrypted Microsoft 365: Microsoft 365 Tenant - Please follow steps below to remediate violation for : Regulate cloud app access to sensitive data, Please follow steps below to remediate violation for : Ensure DLP policies are enabled, Please follow steps below to remediate violation for : Atlassian mobile app security - App data protection, Please follow steps below to remediate violation for : Enable unload request authorization for ServiceNow, Please follow steps below to remediate violation for : Extend M365 sensitivity labeling to assets in Microsoft Purview data map, Please follow steps below to remediate violation for : Disable 'AutoFill', Please follow steps below to remediate violation for : Ensure BitLocker drive compatibility Microsoft Outlook Tenant - Please follow steps below to remediate violation for : Request encryption on device MongoDB Atlas: MongoDB Atlas Organization - Please follow steps below to remediate violation for : Encryption at Rest using your Key Management Okta: Okta Instance - Please follow steps below to remediate violation for : Passkeys Autofill Snowflake: Snowflake Account - Please follow steps below to remediate violation for : Enable Tri Secret And Rekey Opt Out For Image Repository, Please follow steps below to remediate violation for : Enable Tri Secret And Rekey Opt Out For Spcs Block_Storage Zoom: Zoom Account - Please follow steps below to remediate violation for : Lock: Require that all meetings are encrypted using AES
