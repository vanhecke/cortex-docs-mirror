# MWAA environment is publicly accessible misconfiguration detected in code
RuleID: APPSEC2_AWS_66
Sev: HIGH
Cat: Public Exposure
Subcat: Database Endpoints
FW: Terraform, Terraform Plan
Prov: AWS
Tags: cortex-cloud; appsec
src: iac-security/public-exposure/appsec2-aws-66

## Impact

Managed Workflows for Apache Airflow (MWAA) is a managed orchestration service that makes it easier to execute Apache Airflow workflows in the cloud. Ensuring the environment is not publicly accessible helps in preventing unauthorized access. Public accessibility may expose sensitive information or make the environment susceptible to threats. We recommend setting the MWAA environment's webserver_access_mode attribute to PRIVATE_ONLY to ensure that the environment remains inaccessible to the public. If the webserver_access_mode attribute does not exist or is set to any other value, it indicates that the environment may be publicly accessible.

## How to Fix

Resource: aws_mwaa_environment Arguments: webserver_access_mode resource "aws_mwaa_environment" "example" { //... [Other resource configurations] + webserver_access_mode = "PRIVATE_ONLY" }
