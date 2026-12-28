---
description: >-
  Review the Amazon Web Services (AWS) Discovery Engine permissions that Cortex
  Cloud requests during cloud onboarding, organized by role and policy.
tags:
  - cortex-cloud-posture
  - cortex-cloud
---

# Discovery Engine permissions

The Discovery Engine permissions (and Base permissions) form the core of the visibility and asset inventory capabilities of Cortex Cloud. These permissions provide the foundational access necessary for continuous asset discovery and Cloud Security Posture Management (CSPM) scanning across your cloud estate.

The following table lists the roles and policies that Cortex Cloud uses for Discovery Engine:

| Role or policy                                                                                          | Description                                                                                                                                                            | Created when                                       |
| ------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------- |
| [Discovery Policy (Cortex-DISCOVERY-Policy)](discovery-engine/discovery-policy-cortex-discovery-policy) | A customer-managed policy that extends the Base capability's asset discovery coverage beyond what the AWS-managed `ReadOnlyAccess` and `SecurityAudit` policies cover. | Mandatory. Deployed alongside the Base capability. |
