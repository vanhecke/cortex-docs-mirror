# Manage custom rules
> Manage custom Application Security detection rules with Terraform.
Applies to: APPSEC
Other versions: APPSEC `../../application-security-posture-management-aspm/application-security-rules/manage-custom-rules.md`
src: application-security/terraform-workflows/manage-resources/manage-custom-rules

Deploy and maintain custom detection logic programmatically across multiple tenants via Terraform. This enables you to define the logic directly in HCL via the `frameworks` block, ensuring identical rule distribution organization-wide.

### Configuration

Use the `cortexcloud_appsec_rule` resource.

```terraform
# Custom AppSec rule for Terraform
resource "cortexcloud_appsec_rule" "custom_iac_rule" {
  name         = "Custom Terraform Security Rule"
  severity     = "CRITICAL"
  scanner      = "IAC"
  category     = "NETWORKING"
  sub_category = "INGRESS_CONTROLS"
  description  = "Detect insecure ingress configurations in Terraform"

  frameworks {
    name                    = "TERRAFORM"
    definition              = "resource \"aws_security_group\" \"example\" { ingress { cidr_blocks = [\"0.0.0.0/0\"] } }"
    definition_link         = "https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/security_group"
    remediation_description = "Restrict ingress to specific IP ranges"
  }

  labels = ["production", "networking", "aws"]
}
```

For rule schema details, refer to [Rules Schema](https://registry.terraform.io/providers/PaloAltoNetworks/cortexcloud/latest/docs/resources/appsec_rule).

For more information on Application Security rules, refer to [Application Security Rules](../../application-security-posture-management-aspm/application-security-rules.md).
