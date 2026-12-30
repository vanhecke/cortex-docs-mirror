# Redshift clusters version upgrade is not default misconfiguration detected in code

ID: appsec/appsec_aws_141
Severity: Low
Tags: cortex-cloud, appsec

With Allow Version Upgrade feature enabled, the Amazon Redshift engine upgrades (also known as major version upgrades) will occur automatically so the data warehouse service engine can get the newest features, bug fixes or the latest security patches released.

## Response

Resource: aws_redshift_cluster Arguments: allow_version_upgrade resource "aws_redshift_cluster" "default" { ... + allow_version_upgrade = true }
