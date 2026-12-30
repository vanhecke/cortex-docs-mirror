# Terraform workflow

Path: Cortex Cloud Application Security > Application Security Posture Management (ASPM) > Application Security policies > Terraform workflow
Source: https://cortex-docs.paloaltonetworks.com/application-security/application-security-posture-management-aspm/unified-application-security-policies/terraform-workflow-for-policies
Products: cortex-cloud, appsec
Summary: Define and scope Unified Application Security policies with Terraform.
Manage Unified Application Security policies through Terraform in order to programmatically define finding types, evaluation conditions, and enforcement actions. You can bind these policies to specific asset groups to ensure your security guardrails are strictly scoped to the correct environments.

**Configuration**: Use the `cortexcloud_appsec_policy` resource to configure the finding types, conditions, and enforcement actions. All trigger blocks and nested actions must be explicitly defined.

For more information, refer to [Manage resources](../../terraform-workflows/manage-resources.md).
