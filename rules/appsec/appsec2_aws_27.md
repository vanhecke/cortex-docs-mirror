# AWS RDS Postgres Cluster does not have query logging enabled misconfiguration detected in code
RuleID: APPSEC2_AWS_27
Sev: LOW
Cat: Logging
Subcat: Disabled or missing
FW: Terraform, Terraform Plan
Prov: AWS
MappedRule: 75534da4-6dfa-4d6e-b76b-e2d56fbe955a
Tags: cortex-cloud; appsec
src: iac-security/logging/appsec2-aws-27

## Impact

This check ensures that you have enabled query logging set up for your PostgreSQL database instance. An instance needs to have a non-default parameter group and two parameters set - that of log_statement and log_min_duration_statement, these need to be set to all and 1 respectively to get sufficient logs. Note Setting querying logging can expose secrets (including passwords) from your queries, - restrict and encrypt to mitigate.

## How to Fix

You will need to have a resource aws_db_instance that refers to your aws_db_parameter_group attribute: parameter_group_name. With that in place the following parameters need to be set: For more details see the aws docs here: https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/USER_LogAccess.Concepts.PostgreSQL.html resource "aws_rds_cluster_parameter_group" "examplea" { name = "rds-cluster-pg" family = "aurora5.7" description = "RDS default cluster parameter group" + parameter { + name="log_statement" + value="all" + } + parameter { + name="log_min_duration_statement" + value="1" + } }
