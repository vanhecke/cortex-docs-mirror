---
description: >-
  Review the IBM Cloud permissions that Cortex Cloud requests for the
  CortexIamRole{SUFFIX} (IAM Identity) role in the Base (including Discovery
  Engine) capability.
tags:
  - cortex-cloud-posture
  - cortex-cloud
---

# CortexIamRole{SUFFIX} (IAM Identity)

This custom role lets Cortex Cloud read account activity reports, MFA settings, and service ID details.

| Permission                    | Purpose                                                                                                                                                                                                              |
| ----------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `iam-identity.report.create`  | Generate an IAM Identity activity report for the account. Cortex Cloud uses the report for account configuration assessment. Generating a report doesn't change any identity, key, or access policy in your account. |
| `iam-identity.report.get`     | Read IAM Identity activity reports. Cortex Cloud uses this to retrieve the reports that it generates.                                                                                                                |
| `iam-identity.mfa-status.get` | Read the MFA settings of users in the account. Cortex Cloud uses this for account configuration assessment.                                                                                                          |
| `iam-identity.serviceid.get`  | Read service ID details. Cortex Cloud uses this for asset inventory.                                                                                                                                                 |
