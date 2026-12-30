# GCP Vertex AI Metadata Store does not use a Customer Manager Key (CMK) misconfiguration detected in

ID: appsec/appsec_gcp_96
Severity: Low
Tags: cortex-cloud, appsec

This rule identifies Vertex AI Metadata Stores which are encrypted with default KMS keys and not with Keys managed by Customer. It is a best practice to use customer-managed KMS Keys to encrypt your Vertex AI Metadata Store data. It gives you full control over the encrypted data.

## Response

Resource: google_vertex_ai_metadata_store Arguments: region.encryption_spec.kms_key_name resource "google_vertex_ai_metadata_store" "pass" { name = "test-store" description = "Store to test the terraform module" region = "us-central1" encryption_spec { kms_key_name=google_kms_crypto_key.example.name } }
