# UAI asset ID in cloud and agent issues

Path: Cortex Cloud Runtime Security > Cases and issues > Investigation and response > Investigate issues > UAI asset ID in cloud and agent issues
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-runtime-security/cases-and-issues/investigation-and-response/investigate-issues/uai-asset-id-in-cloud-and-agent-issues
Products: cortex-cloud-runtime, cortex-cloud
Summary: Understand when cloud and agent issues include Unified Assets Inventory (UAI) asset IDs and what missing IDs mean.
Which issues include the Unified Assets Inventory (UAI) asset ID, and what to do when the ID is missing.

The UAI asset ID identifies an asset in the Cortex Cloud asset inventory. When an issue includes the UAI asset ID of an involved asset, you can tie the issue to the exact asset it affects instead of matching names or resource identifiers by hand.

### Issues that include the UAI asset ID

The following table lists the issues that include the UAI asset ID.

| Issue type | Assets with a UAI asset ID | Use when |
| --- | --- | --- |
| Cloud issues | Identities and resources involved in the issue | Confirm which identity acted and which resource it changed, and review each in the asset inventory. |
| Agent issues enriched with cloud context | Cloud assets involved in the issue | Tie agent activity to the cloud asset it affects. |

### When the UAI asset ID is missing

An issue includes the UAI asset ID only for assets found in the asset inventory. When an involved asset has no UAI asset ID, Cortex Cloud has no inventory record for the asset. A common cause is a cloud account that isn't onboarded to Cortex Cloud. Onboard the cloud account so that Cortex Cloud can record the assets in the account.

> **Note:** In cloud audit log issues, assets that aren't in the asset inventory still appear in the attack graph, without **View details**.
