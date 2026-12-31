# Alibaba Cloud Mongodb instance does not use SSL misconfiguration detected in code
RuleID: APPSEC_ALI_42
Sev: LOW
Cat: Public Exposure
Subcat: Encryption And Protocols
FW: Terraform
Prov: ALIBABA_CLOUD
Tags: cortex-cloud; appsec
src: iac-security/public-exposure/appsec-ali-42

## Impact

This rule ensures that MongoDB instances in Alibaba Cloud are configured to use SSL (Secure Sockets Layer). Enforcing SSL helps in securing communication between the clients and the database server by encrypting the data transmitted over the network. This ensures data privacy and security, protecting sensitive information from being intercepted during transmission. Failing to enable SSL can result in unencrypted data transmission, making it vulnerable to eavesdropping and potential data breaches.

## How to Fix

Resource: alicloud_mongodb_instance Attribute: ssl_action To mitigate this issue, ensure that the ssl_action attribute in the alicloud_mongodb_instance resource is set to Open or Update. Example: resource "alicloud_mongodb_instance" "example" { ... + ssl_action = "Open" }
