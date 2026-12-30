# Policies

Path: Cortex XSIAM APIs > ASPM, CICD and Application Security > Policies
Source: https://cortex-docs.paloaltonetworks.com/xsiam-api/aspm-cicd-and-application-security/policies
Part: 8 of 10
## Update an AppSec policy

> Updates a custom policy. Out-of-the-box policies cannot be updated.\
> \
> The request body must include a valid, non-empty `conditions` object, even when you only change another field. All other fields are optional, and fields you omit keep their current values. For example, to disable a policy, send `enabled: false` together with the policy's `conditions`.\
> \
> When you disable a policy, open issues that matched only that policy are auto-resolved on the next scan, and the API returns a policy impact notice (`200`). To preview the effect without disabling the policy, set `estimateIssuesImpactOnly=true`; this is supported only when the body sets `enabled: false`. Any other update returns `204` with no body.\
> \
> For the fields you can use in `conditions` and `scope`, see the Supported Condition Fields and Supported Scope Fields tables.\
> \
> **Required role:** Any role with AppSec Policies (`app_sec_policies_edit`) set to Edit.\
> \
> **Required license:** Cortex XSIAM Premium: Application Security add-on. Cloud Posture and Cloud Runtime Security are included. Cortex XSIAM Enterprise or Cortex XSIAM NG SIEM: either the Cloud Posture add-on or Cloud Runtime Security, together with the Application Security add-on. Cortex XSIAM Enterprise Plus: not supported. Available on platform tenants only.

