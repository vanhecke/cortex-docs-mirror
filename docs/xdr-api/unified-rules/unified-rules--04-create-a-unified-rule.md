# Unified Rules

Path: Cortex XDR 6.x APIs > Unified Rules
Source: https://cortex-docs.paloaltonetworks.com/xdr-api/unified-rules/unified-rules
Part: 4 of 9
## Create a unified rule

> Creates a linked Cloud Security (CSPM) and AppSec rule pair in a single operation.\
> \
> The endpoint first creates the Cloud Security rule through the Detection Rules API, then creates the AppSec rule with the Cloud Security rule ID `cspmRuleId` automatically injected to link the two rules. If the AppSec rule creation fails, the Cloud Security rule is automatically rolled back (deleted) to prevent orphaned rules.\
> \
> > **Note:** The `cspmRuleId` and `shouldConnectToCspm` fields are managed automatically by this endpoint. Do not include them in the `appsec` request body.\
> \
> **Required license:** Cortex XDR with the Cortex Cloud Posture Management or Cortex Cloud Runtime Security with Application Security add-on.

