# GCP resources that support labels do not have labels misconfiguration detected in code

ID: appsec/appsec_gcp_custom_1
Severity: Low
Tags: cortex-cloud, appsec

Many different types of GCP resources support labels. Labels allow you to add metadata to a resource to help identify ownership, perform cost / billing analysis, and to enrich a resource with other valuable information, such as descriptions and environment names. While there are many ways that labels can be used, we recommend you follow a labeling practice. View Google's recommended labeling best practices here.

## Response

The example below shows how to label a security group in Terraform. The syntax is generally the same for any label-enabled resource type. "resource "google_storage_bucket" "auto-expire" { name = "auto-expiring-bucket" location = "US" force_destroy = true + label { + type = prod } lifecycle_rule { condition { age = 3 } action { type = "Delete" } } } ", }
