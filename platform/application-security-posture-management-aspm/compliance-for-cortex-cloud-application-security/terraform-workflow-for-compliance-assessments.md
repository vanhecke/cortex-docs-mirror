# Terraform workflow for Compliance assessments
> Schedule recurring IaC and CI/CD compliance audits with Terraform.
Applies to: APPSEC
src: application-security/application-security-posture-management-aspm/compliance-for-cortex-cloud-application-security/terraform-workflow-for-compliance-assessments

Automate recurring compliance audits for your Infrastructure-as-Code (IaC) repositories and CI/CD assets. As new Asset Groups are provisioned, Terraform automatically schedules audits and configures report distribution.

**Prerequisites**: Requires an existing Asset Group ID and the target Compliance Standard ID

**Configuration**: Use the cortexcloud\_compliance\_assessment\_profile resource

**How it works**: You define the target standard, the assets to scan, and the automated reporting schedule using standard Cron syntax.

For more information, refer to [Manage resources](../../terraform-workflows/manage-resources.md).
