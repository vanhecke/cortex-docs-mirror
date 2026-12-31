# Alibaba Cloud RDS instance has log_disconnections disabled misconfiguration detected in code
RuleID: APPSEC_ALI_36
Sev: LOW
Cat: Logging
Subcat: Disabled or missing
FW: Terraform
Prov: ALIBABA_CLOUD
Tags: cortex-cloud; appsec
src: iac-security/logging/appsec-ali-36

## Impact

This rule ensures that the log_disconnections parameter is enabled for Alibaba Cloud RDS instances. Enabling this parameter helps log disconnection events, which can be useful for monitoring, troubleshooting, and auditing purposes. Capturing these logs provides insights into connection behaviors and can help detect anomalies or potential issues with database connections. Disabling this parameter may result in a lack of visibility into disconnection events, potentially hindering diagnostic and monitoring efforts.

## How to Fix

Resource: alicloud_rds_instance Arguments: log_disconnections To mitigate this issue, ensure the log_disconnections parameter is set to on in the RDS instance configuration. Example: resource "alicloud_rds_instance" "example" { ... parameter { + name = "log_disconnections" + value = "on" } }
