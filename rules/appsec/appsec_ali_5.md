# Alibaba Cloud Action Trail Logging is not enabled for all events misconfiguration detected in code
RuleID: APPSEC_ALI_5
Sev: MEDIUM
Cat: Logging
Subcat: Disabled or missing
FW: Terraform
Prov: ALIBABA_CLOUD
Tags: cortex-cloud; appsec
src: iac-security/logging/appsec-ali-5

## Impact

This rule ensures that Action Trail in Alibaba Cloud is configured to log all events. Action Trail allows for governance, compliance, and auditing over your Alibaba Cloud account by recording the actions taken on your account. Logging all events ensures that all user and API actions are recorded, providing a comprehensive history of activity for security analysis. Failing to log all events can result in incomplete logging data, which could obscure the audit trail and hinder investigations and compliance efforts.

## How to Fix

Resource: alicloud_actiontrail_trail Arguments: event_rw To mitigate this issue, ensure the event_rw attribute in the alicloud_actiontrail_trail resource is set to All. Example: resource "alicloud_actiontrail_trail" "example" { ... + event_rw = "All" }
