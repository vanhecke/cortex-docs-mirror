---
description: >-
  Review the IBM Cloud permissions that Cortex XSIAM requests for the
  CortexIamRole{SUFFIX} (IAM Identity) role in the Base (including Discovery
  Engine) capability.
tags:
  - cortex-xsiam
  - data-ingestion
  - onboarding
---

# CortexIamRole{SUFFIX} (IAM Identity)

This custom role lets Cortex XSIAM read account activity reports, MFA settings, and service ID details.

| Permission                    | Purpose                                                                                                                                                                                                              |
| ----------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `iam-identity.report.create`  | Generate an IAM Identity activity report for the account. Cortex XSIAM uses the report for account configuration assessment. Generating a report doesn't change any identity, key, or access policy in your account. |
| `iam-identity.report.get`     | Read IAM Identity activity reports. Cortex XSIAM uses this to retrieve the reports that it generates.                                                                                                                |
| `iam-identity.mfa-status.get` | Read the MFA settings of users in the account. Cortex XSIAM uses this for account configuration assessment.                                                                                                          |
| `iam-identity.serviceid.get`  | Read service ID details. Cortex XSIAM uses this for asset inventory.                                                                                                                                                 |
