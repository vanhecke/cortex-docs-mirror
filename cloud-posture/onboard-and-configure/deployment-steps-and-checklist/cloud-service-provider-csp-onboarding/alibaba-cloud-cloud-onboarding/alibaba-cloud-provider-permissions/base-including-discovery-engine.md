---
description: >-
  Review the Alibaba Cloud Base (Including Discovery Engine) permissions that
  Cortex Cloud requests during cloud onboarding, organized by role and policy.
tags:
  - cortex-cloud
  - cortex-cloud-posture
---

# Base (Including Discovery Engine) permissions

Base and Discovery Engine permissions represent the foundational, mandatory role and policy assignments required to successfully onboard your Alibaba Cloud account to Cortex Cloud. They provide read-only inventory of Alibaba Cloud resources (Discovery) and read-only analysis of RAM identities and policies (Base).

> **Important:** The Base and Discovery Engine capabilities are mandatory. Cortex Cloud deploys them automatically when you onboard an Alibaba Cloud account. This onboarding includes no other capabilities.

The following table lists the roles and policies that Cortex Cloud uses for Base (Including Discovery Engine):

| Role or policy                                                                                                                                             | Description                                                                                                                                                                            | Created when             |
| ---------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------ |
| [Base Cortex Cloud platform role (CortexPlatformRole-{suffix})](base-including-discovery-engine/base-cortex-cloud-platform-role-cortexplatformrole-suffix) | This custom Alibaba Cloud RAM role contains the read-only permissions needed for Cortex Cloud to inventory Alibaba Cloud resources and analyze RAM users, roles, groups, and policies. | Account onboarding only. |
