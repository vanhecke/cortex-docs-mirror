# Glue Data Catalog encryption is not enabled misconfiguration detected in code

ID: appsec/appsec_aws_94
Severity: High
Tags: cortex-cloud, appsec

This examines the resource aws_glue_data_catalog_encryption_settings and checks that encryption is set up. The properties encrypted_at_rest and connection_encrypted in the blocks connection_password_encryption and encryption_at_rest are examined.

## Response

Resource AWS::Glue::DataCatalogEncryptionSettings Arguments Properties.DataCatalogEncryptionSettings Resources: Example: Type: 'AWS::Glue::DataCatalogEncryptionSettings' Properties: ... DataCatalogEncryptionSettings: ConnectionPasswordEncryption: ... + ReturnConnectionPasswordEncrypted: True EncryptionAtRest: ... + CatalogEncryptionMode: "SSE-KMS"
