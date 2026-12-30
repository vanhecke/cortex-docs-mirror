# GitHub Repository defined in Terraform doesn't have vulnerability alerts enabled misconfiguration de

ID: appsec/appsec_git_3
Severity: Low
Tags: cortex-cloud, appsec

GitHub has the ability to scan dependencies for vulnerabilities. To enable this, you must also enable it at the owner level as well. By default, this is enabled for public repos but not for private repos.

## Response

Resource: github_repository Attribute: vulnerability_alerts resource "github_repository" "example" { name = "example" description = "Example repository" private = true # or false for public repositories # Enable vulnerability alerts for the repository + vulnerability_alerts = true # ... other configurations ... # If the repository is archived, alerts are disabled, and this configuration will not apply # archived = false }
