# Automation Policy (Cortex-Automation-Policy)

Path: Cortex XDR Documentation > Configure Cortex XDR > Cortex XDR Data Sources and Connectors > Cloud service provider (CSP) onboarding > Amazon Web Services cloud onboarding > Amazon Web Services (AWS) provider permissions > Automations permissions > Automation Policy (Cortex-Automation-Policy)
Source: https://cortex-docs.paloaltonetworks.com/cortex-xdr/configure-cortex-xdr/cortex-xdr-data-sources/cloud-service-provider-csp-onboarding/amazon-web-services-cloud-onboarding/amazon-web-services-aws-provider-permissions/automations/automation-policy-cortex-automation-policy
Products: cortex-xdr
Summary: Review the Amazon Web Services (AWS) permissions that Cortex XDR requests for the Automation Policy (Cortex-Automation-Policy) in the Automations capability.
A customer-managed policy that grants the Base capability's `CortexPlatformRole` write and delete actions across multiple AWS service categories (EC2, S3, IAM, KMS, Lambda, RDS, EKS, ECS, SSM, Secrets Manager, and others) so Cortex XDR can execute response and remediation playbooks against any resource the playbook targets. Statements are scoped by action, not by tag or resource ARN. Every statement uses `Resource: "*"`, which is what allows playbooks to act on resources Cortex XDR did not itself create.

**Attached to `CortexPlatformRole`.**

|  |  |
| --- | --- |
| Created when | Automation capability enabled. |
| Attached to | `CortexPlatformRole` |

**`Cortex-Automation-Policy` permissions:**


## Parts

- [Part 2](automation-policy-cortex-automation-policy--02-part-2.md)
- [Part 3](automation-policy-cortex-automation-policy--03-part-3.md)
- [Part 4](automation-policy-cortex-automation-policy--04-part-4.md)
