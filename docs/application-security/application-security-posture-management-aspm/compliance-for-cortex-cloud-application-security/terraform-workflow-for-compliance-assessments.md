# Terraform workflow for Compliance assessments

Path: Cortex Cloud Application Security > Application Security Posture Management (ASPM) > Compliance for Cortex Cloud Application Security > Terraform workflow for Compliance assessments
Source: https://cortex-docs.paloaltonetworks.com/application-security/application-security-posture-management-aspm/compliance-for-cortex-cloud-application-security/terraform-workflow-for-compliance-assessments
Products: cortex-cloud, appsec
Summary: Schedule recurring IaC and CI/CD compliance audits with Terraform.
Automate recurring compliance audits for your Infrastructure-as-Code (IaC) repositories and CI/CD assets. As new Asset Groups are provisioned, Terraform automatically schedules audits and configures report distribution.

**Prerequisites**: Requires an existing Asset Group ID and the target Compliance Standard ID

**Configuration**: Use the cortexcloud_compliance_assessment_profile resource

**How it works**: You define the target standard, the assets to scan, and the automated reporting schedule using standard Cron syntax.

For more information, refer to [Manage resources](../../terraform-workflows/manage-resources.md).
