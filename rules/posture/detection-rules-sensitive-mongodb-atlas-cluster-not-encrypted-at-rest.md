# Sensitive MongoDB Atlas Cluster Not Encrypted at Rest
Sev: Low
Type: Detection
Cat: DATA
Module: DSPM
Assets: MONGODB_ATLAS_CLUSTER
GenFinding: no
Tactic: TA0009 (TA0009)
Tech: T1530 (T1530)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/sensitive-mongodb-atlas-cluster-not-encrypted-at-rest

## Description

This rule detects MongoDB Atlas clusters that store sensitive data without a customer-managed encryption key. When encryption at rest relies solely on the provider-managed default key, the organization cannot independently rotate or revoke the key, and it loses the ability to cryptographically deny access to the stored data. Customer-managed keys are recommended for every asset that holds sensitive data.

## Remediation

Manual steps: MongoDB Atlas Cluster - Enable Customer-Managed Encryption at Rest for the MongoDB Atlas Cluster: Sign in to MongoDB Atlas and select the project that contains the cluster {entity}. Navigate to Security > Advanced and enable Encryption at Rest using your Key Management for the project, providing the credentials and key details for AWS KMS, Azure Key Vault, or Google Cloud KMS. Return to the Database view, locate the cluster and click Edit Configuration. Under Additional Settings, turn on Encryption at Rest using your Key Management, then click Review Changes and apply them. MongoDB Atlas Cluster - Remove Sensitive Data from the MongoDB Atlas Cluster: Sign in to MongoDB Atlas and select the project that contains the cluster {entity}. Open the cluster and click Browse Collections to review the databases and collections it stores. Identify the collections that hold sensitive data. Use the Evidence section of this issue in Cortex to get insights on the sensitive data. Delete, redact, or mask the sensitive documents, or drop the collection entirely if it is no longer needed.
