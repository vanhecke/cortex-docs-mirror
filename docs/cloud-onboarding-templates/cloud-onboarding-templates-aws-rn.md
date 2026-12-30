# AWS

Path: Cloud Onboarding Templates > AWS
Source: https://cortex-docs.paloaltonetworks.com/cloud-onboarding-template-releases/cloud-onboarding-templates-aws-rn
Products: cortex-cloud, cortex-cloud-runtime, cortex-cloud-posture, cortex-xsiam
## 2026-10-20

### CloudFormation

#### GENERAL

* Improved onboarding speed for large organizations by deploying to up to 50% of accounts in parallel (configurable) (organization and account group onboarding only).
* Added an optional setting to deploy only to specific organizational units (OUs); by default, all accounts in the organization are still included (organization onboarding only).

#### DISCOVERY

* Added asset discovery for Amazon Bedrock AgentCore resources (agent runtimes, runtime endpoints, runtime versions, code interpreters, gateways, gateway targets, and harnesses).
* Added asset discovery for 10 new Amazon SageMaker resource types, including domains, spaces, apps, user profiles, notebook instances, training jobs, and code repositories.
* Added discovery of resource-based policies for Bedrock AgentCore agent runtimes, runtime endpoints, and gateways.
* Removed unused permissions from the onboarding role.

#### AUDIT_LOGS

* Improved Control Tower log collection onboarding speed by deploying to up to 50% of accounts in parallel (configurable) (Custom (BYOB) log collection; organization onboarding only).

### Terraform

#### DISCOVERY

* Added asset discovery for Amazon Bedrock AgentCore resources (agent runtimes, runtime endpoints, runtime versions, code interpreters, gateways, gateway targets, and harnesses).
* Added asset discovery for 10 new Amazon SageMaker resource types, including domains, spaces, apps, user profiles, notebook instances, training jobs, and code repositories.
* Added discovery of resource-based policies for Bedrock AgentCore agent runtimes, runtime endpoints, and gateways.
* Removed unused permissions from the onboarding role.
