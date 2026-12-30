# A GitHub workflow is using action with CRITICAL severity CVE

ID: appsec/appsec_cicd_344
Severity: Critical
Tags: cortex-cloud, appsec

The GitHub workflow which calls a 3rd party action with a CRITICAL severity CVE introduces a "weakest link" scenario where the build environment—and by extension, the production code—is exposed to exploitation through the automated workflow.
