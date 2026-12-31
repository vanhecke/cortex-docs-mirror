# Gitlab project defined in Terraform does not prevent secrets misconfiguration detected in code
RuleID: APPSEC_GLB_3
Sev: MEDIUM
Cat: Storage
Subcat: Permissions
FW: Terraform
Prov: OTHER
Tags: cortex-cloud; appsec
src: iac-security/storage/appsec-glb-3

## Impact

In GitLab, administrators can turn on the capability to identify and block secrets in merge requests (MR).

## How to Fix

Resource: gitlab_project Attribute: prevent_secrets resource "gitlab_project" "example-two" { ... push_rules { ... + prevent_secrets = true } }
