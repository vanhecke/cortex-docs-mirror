---
description: >-
  Review the Amazon Web Services (AWS) Agentless Disk Scanning (ADS) permissions
  that Cortex Cloud requests during cloud onboarding, organized by role and
  policy.
tags:
  - cortex-cloud-runtime
  - cortex-cloud
---

# Agentless Disk Scanning (ADS) permissions

A customer-managed policy that ADS attaches to the Base capability's `CortexPlatformRole`. ADS does not create a separate IAM Role.

The following table lists the roles and policies that Cortex Cloud uses for Agentless Disk Scanning (ADS):

| Role or policy                                                                             | Description                                                                                | Created when                                |
| ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ | ------------------------------------------- |
| [ADS Policy (Cortex-ADS-Policy)](agentless-disk-scanning-ads/ads-policy-cortex-ads-policy) | A customer-managed policy that ADS attaches to the Base capability's `CortexPlatformRole`. | Agentless Disk Scanning capability enabled. |
