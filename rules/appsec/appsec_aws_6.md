# AWS Elasticsearch does not have node-to-node encryption enabled misconfiguration detected in code
RuleID: APPSEC_AWS_6
Sev: MEDIUM
Cat: Public Exposure
Subcat: Encryption And Protocols
FW: CloudFormation, Serverless, Terraform, Terraform Plan
Prov: AWS
Tags: cortex-cloud; appsec
src: iac-security/public-exposure/appsec-aws-6

## Impact

The AWS Elasticsearch Service allows you to host sensitive workloads with node-to-node encryption using Transport Layer Security (TLS) for all communications between instances in a cluster. Node-to-node encryption ensures that any data sent to the Amazon Elasticsearch Service domain over HTTPS remains encrypted in-flight while it is being distributed and replicated between the nodes.

## How to Fix

Resource: AWS::Elasticsearch::Domain Argument: Properties.NodeToNodeEncryptionOptions.Enabled { "Resources: ElasticsearchDomain: Type: AWS::Elasticsearch::Domain Properties: ... NodeToNodeEncryptionOptions: + Enabled: True", }
