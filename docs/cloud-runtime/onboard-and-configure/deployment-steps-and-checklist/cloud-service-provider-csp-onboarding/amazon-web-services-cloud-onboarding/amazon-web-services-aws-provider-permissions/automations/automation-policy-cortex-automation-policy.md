# Automation Policy (Cortex-Automation-Policy)

Path: Cortex Cloud Runtime Security > Onboard and Configure > Deployment steps and checklist > Cloud service provider (CSP) onboarding > Amazon Web Services cloud onboarding > AWS provider permissions > Automations permissions > Automation Policy (Cortex-Automation-Policy)
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-runtime-security/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/amazon-web-services-cloud-onboarding/amazon-web-services-aws-provider-permissions/automations/automation-policy-cortex-automation-policy
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-posture-management/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/amazon-web-services-cloud-onboarding/amazon-web-services-aws-provider-permissions/automations/automation-policy-cortex-automation-policy
Applies to: Cortex Cloud
Products: cortex-cloud-runtime, cortex-cloud
Summary: Review the Amazon Web Services (AWS) permissions that Cortex Cloud requests for the Automation Policy (Cortex-Automation-Policy) in the Automations capability.

A customer-managed policy that grants the Base capability's `CortexPlatformRole` write and delete actions across multiple AWS service categories (EC2, S3, IAM, KMS, Lambda, RDS, EKS, ECS, SSM, Secrets Manager, and others) so Cortex Cloud can execute response and remediation playbooks against any resource the playbook targets. Statements are scoped by action, not by tag or resource ARN. Every statement uses `Resource: "*"`, which is what allows playbooks to act on resources Cortex Cloud did not itself create.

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
