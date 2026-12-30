# Actions Role (cortex-actions-{suffix})

Path: Cortex Cloud Runtime Security > Onboard and Configure > Deployment steps and checklist > Cloud service provider (CSP) onboarding > Microsoft Azure cloud onboarding > Microsoft Azure provider permissions > Discovery Engine permissions > Actions Role (cortex-actions-{suffix})
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-runtime-security/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/microsoft-azure-cloud-onboarding/microsoft-azure-provider-permissions/discovery-engine/actions-role-cortex-actions-suffix
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-posture-management/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/microsoft-azure-cloud-onboarding/microsoft-azure-provider-permissions/discovery-engine/actions-role-cortex-actions-suffix
Applies to: Cortex Cloud
Products: cortex-cloud-runtime, cortex-cloud
Summary: Review the Microsoft Azure permissions that Cortex Cloud requests for the Actions Role (cortex-actions-{suffix}) in the Discovery Engine capability.

Custom Azure RBAC role with the read-like posture-assessment actions Cortex Cloud needs in addition to plain reads. Read-only.

|  |  |
| --- | --- |
| Created when | All onboarding scopes. |
| Assigned to | Cortex Cloud Service Principal. |
| Assignment scope | Matches the onboarded scope. |
| Used by | Cortex Cloud asset discovery to read metadata across the Azure resource types Cortex Cloud scans. |

**`cortex-actions-{suffix}` permissions:**


## Parts

- [Part 2](actions-role-cortex-actions-suffix--02-part-2.md)
- [Part 3](actions-role-cortex-actions-suffix--03-part-3.md)
- [Part 4](actions-role-cortex-actions-suffix--04-part-4.md)
- [Part 5](actions-role-cortex-actions-suffix--05-part-5.md)
