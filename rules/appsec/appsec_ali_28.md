# Alibaba Cloud KMS Key is disabled misconfiguration detected in code

ID: appsec/appsec_ali_28
Severity: Low
Tags: cortex-cloud, appsec

This rule ensures that Alibaba Cloud KMS (Key Management Service) keys are enabled. Enabling KMS keys ensures they are active and can be used for cryptographic operations such as data encryption and decryption. Disabled keys cannot perform these operations, which may cause disruptions in applications relying on the keys. Keeping KMS keys enabled ensures they remain operational and available for secure data handling processes.

## Response

Resource: alicloud_kms_key Arguments: status To mitigate this issue, ensure the status attribute in the alicloud_kms_key resource is set to Enabled. Example: resource "alicloud_kms_key" "example" { ... + status = "Enabled" }
