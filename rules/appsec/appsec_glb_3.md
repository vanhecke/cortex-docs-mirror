# Gitlab project defined in Terraform does not prevent secrets misconfiguration detected in code

ID: appsec/appsec_glb_3
Severity: Medium
Tags: cortex-cloud, appsec

In GitLab, administrators can turn on the capability to identify and block secrets in merge requests (MR).

## Response

Resource: gitlab_project Attribute: prevent_secrets resource "gitlab_project" "example-two" { ... push_rules { ... + prevent_secrets = true } }
