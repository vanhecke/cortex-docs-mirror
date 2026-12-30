# MongoDB Atlas Cluster Without Customer-Managed Encryption at Rest

ID: posture/finding-rules-mongodb-atlas-cluster-without-customer-managed-encryption-at-rest
Severity: Low
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

The MongoDB Atlas cluster is not configured with a customer-managed encryption key, so the data at rest is protected only by the provider-managed default key and the organization cannot independently control or revoke access to it.
