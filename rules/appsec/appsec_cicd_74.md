# Variable is not scoped to an environment

ID: appsec/appsec_cicd_74
Severity: Medium
Tags: cortex-cloud, appsec

Repository CI/CD environment variables in projects and groups can be scoped to project environments in order to limit access of pipelines to them. Sensitive variables that are not scoped can be accessed by in secure pipelines (for example, on test environments), without proper controls on accessing these variables.

## Response

To limit a variable scope: Browse to the relevant project or group Settings. Under CI/CD, expand Variables. Edit the environment variable and assign it to an environment scope.
