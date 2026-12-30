# Unified Rules

Path: Cortex XSIAM APIs > Unified Rules
Source: https://cortex-docs.paloaltonetworks.com/xsiam-api/unified-rules/unified-rules
Part: 8 of 9
## Delete a unified rule

> Deletes both the AppSec and Cloud Security rules in a unified rule pair in a single operation.\
> \
> The `ruleId` path parameter is the **AppSec rule ID**. You can retrieve this value from the `id` field in the response of [List unified rules](#operation/ListUnifiedRules).\
> \
> **Partial failure handling:** The AppSec rule is always deleted first, followed by the linked Cloud Security rule. If the AppSec rule is deleted successfully but the subsequent Cloud Security rule deletion fails, the endpoint returns a `207 Multi-Status` response with per-rule status details, and the Cloud Security rule may be left orphaned. There is no scenario where the Cloud Security rule is deleted but the AppSec rule deletion fails.\
> \
> **Required license:** Cortex XSIAM Premium. In Cortex XSIAM Enterprise and Cortex NG SIEM, requires the Cortex Cloud Posture Management add-on. Some APIs also require the AppSec add-on. 

