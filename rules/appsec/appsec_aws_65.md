# AWS ECS cluster with container insights feature disabled misconfiguration detected in code
RuleID: APPSEC_AWS_65
Sev: LOW
Cat: Monitoring
Subcat: Performance Monitoring
FW: CloudFormation, Serverless, Terraform, Terraform Plan
Prov: AWS
MappedRule: 577ef22c-f4c5-4a54-8aa0-cc6f58275777
Tags: cortex-cloud; appsec
src: iac-security/monitoring/appsec-aws-65

## Impact

Container Insights can be used to collect, aggregate, and summarize metrics and logs from containerized applications and microservices. They can also be extended to collect metrics at the cluster, task, and service levels. Using Container Insights allows you to monitor, troubleshoot, and set alarms for all your Amazon ECS resources. It provides a simple to use native and fully managed service for managing ECS issues. We recommend that for existing clusters you use the AWS CLI; and for new clusters, you use either the Amazon ECS console, or the AWS CLI.

## How to Fix

Resource: AWS::ECS::Cluster Arguments: Properties.ClusterSettings Resources: ECSCluster: Type: 'AWS::ECS::Cluster' Properties: ... + ClusterSettings: + - Name: 'containerInsights' + Value: 'enabled'
