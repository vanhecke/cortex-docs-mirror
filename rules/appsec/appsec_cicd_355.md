# A GitHub workflow is using action with HIGH severity CVE

ID: appsec/appsec_cicd_355
Severity: High
Tags: cortex-cloud, appsec

The GitHub workflow which calls a 3rd party action with a HIGH severity CVE introduces a "weakest link" scenario where the build environment—and by extension, the production code—is exposed to exploitation through the automated workflow.
