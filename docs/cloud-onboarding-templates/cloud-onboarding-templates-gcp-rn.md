# GCP

Path: Cloud Onboarding Templates > GCP
Source: https://cortex-docs.paloaltonetworks.com/cloud-onboarding-template-releases/cloud-onboarding-templates-gcp-rn
Products: cortex-cloud, cortex-cloud-runtime, cortex-cloud-posture, cortex-xsiam
## 2026-10-20

### Terraform

#### GENERAL

* Added asset discovery for Gemini Agent Platform resources, including managed agents, MCP servers, reasoning engines, agent identities and credentials, agent gateways, gateway policies, agent registries, and agent skills.
* Added discovery of auth providers for Gemini Agent Platform agent credentials, reasoning engine agent-identity bindings, and Agent Gateway authorization extensions.
* Added permission to list IAM policy bindings.
* Fixed an issue that could force the onboarding role to be re-created during an upgrade.

#### AUTOMATION

* Added permissions for automation to manage resources across Compute Engine, Cloud KMS (including encrypt/decrypt), Cloud Storage (including IAM), Cloud Functions, Google Kubernetes Engine, Cloud Logging, and Resource Manager.
* Added permission to invoke Cloud Functions, and replaced the network peering update permission with more specific add/remove peering permissions.
