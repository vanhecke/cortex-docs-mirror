# Quick Actions
> Run Cortex response actions quickly from issues, cases, and investigations.
Applies to: XSIAM XDR CLOUD-PM CLOUD-RT AGENTIX
src: cortex-xsiam/configure-cortex-xsiam/automations/quick-actions, cortex-xdr/detect-investigate-and-respond-to-threats/investigate-and-respond-to-cases/automation/quick-actions, cortex-cloud-posture-management/cases-and-issues/investigation-and-response/automation/quick-actions, cortex-cloud-runtime-security/cases-and-issues/investigation-and-response/automation/quick-actions, cortex-agentix/configure-cortex-agentix/automations/quick-actions

Quick Actions are preset single commands that enable you to automate basic tasks such as creating tickets in third-party systems, sending Slack messages, and changing issue severity.

You can use quick actions for the following:

[only XSIAM XDR CLOUD-RT AGENTIX]

* **Automation rules**: You can create predefined rules to run Quick Actions as issues are created. For more information, see [Create an automation rule](create-an-automation-rule.md)
* **Manual execution**: When investigating an issue, in the **Issues** table, you can right-click to **Run an Automation** on one or more issues. For more information, see [Run an automation on an issue](../../detect-investigate-and-respond-to-threats/investigation-and-response/investigate-issues/run-an-automation-on-an-issue.md).

[/only]

[only CLOUD-PM]

* **Automation rules**: You can create predefined rules to run Quick Actions as issues are created. For more information, see [Create an automation rule](create-an-automation-rule.md).
* **Manual execution**: When investigating an issue, in the **Issues** table, you can right-click to **Run an Automation** on one or more issues. For more information, see [Run an automation on an issue](../../detect-investigate-and-respond-to-threats/investigation-and-response/investigate-issues/run-an-automation-on-an-issue.md).

[/only]

By default, Quick Actions run using all available integration instances that contain the command. When selecting a Quick Action to run on an issue or to use for an automation rule, you can also choose one specific integration instance.

When you run an automation from the **Issues** table, in some cases the system provides recommended Quick Actions, based on the context. Quick Actions may also be provided in Recommended Automation Rules.

[only XSIAM]

**Note:**
Quick Actions appear as War Room entries, but not in the Work Plan.

[/only]

[only CLOUD-PM CLOUD-RT AGENTIX]

**Note:**
Quick Actions appear as War Room entries, but do not appear in the Work Plan.

[/only]

[only XSIAM CLOUD-PM CLOUD-RT]

### **Access attributes in the Unified Asset Inventory**

[/only]

[only XSIAM]

[shared B0020]

[/only]

[only XSIAM CLOUD-PM CLOUD-RT]

Quick Actions can automatically populate parameters such as region, account ID, and tags, based on asset data. When a Quick Action is triggered manually by a user or automatically through an automation rule, it can reference UAI attributes for the relevant asset(s) in the issue context and use those attributes as input. The issue must contain the relevant `Asset ID`.

The syntax to reference attributes in the UAI is `${asset.xdm.asset.attributename}`. To find the property path in the XDM data set, see the asset data card for the asset in the **Inventory** page. For example, to print the region for the asset, enter `!print value=${asset.xdm.asset.cloud.region}`. You can also run Quick Actions directly on the asset using `${asset.xdm.asset}`.

[/only]

[only XDR]

**Note:**
Quick Actions appear as War Room entries, but do not appear in the Work Plan.

[/only]
