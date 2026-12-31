# Alibaba Cloud RDS instance does not use SSL misconfiguration detected in code
RuleID: APPSEC_ALI_20
Sev: LOW
Cat: Public Exposure
Subcat: Encryption And Protocols
FW: Terraform
Prov: ALIBABA_CLOUD
Tags: cortex-cloud; appsec
src: iac-security/public-exposure/appsec-ali-20

## Impact

This rule ensures that RDS instances in Alibaba Cloud use SSL to protect data in transit. Using SSL for database connections helps to encrypt data and prevent unauthorized interception or tampering of data. Failing to enable SSL for RDS instances can result in sensitive data being transmitted in plaintext, making it vulnerable to interception and attacks.

## How to Fix

Resource: alicloud_db_instance Attribute: ssl_action To mitigate this issue, ensure that the ssl_action attribute in the alicloud_db_instance resource is set to "Open" or "Update". Example: resource "alicloud_db_instance" "example" { ... + ssl_action = "Open" }
