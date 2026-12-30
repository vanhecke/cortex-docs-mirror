# Change an agent type

Path: Cortex XDR Documentation > Protect your endpoints > Install and manage endpoints > Set up endpoint protection > Change an agent type
Source: https://cortex-docs.paloaltonetworks.com/cortex-xdr/protect-your-endpoints/install-and-manage-endpoints/set-up-endpoint-protection/change-an-agent-type
Products: cortex-xdr
You can change the agent type of installed Cortex XDR agents from Targeted to Standard. Standard is the full Cortex XDR agent, so the change adds all Cortex XDR capabilities to the endpoint, such as real-time event collection and active prevention. You don't need to reinstall the agent, and you can change the agent type for multiple endpoints at a time.

To change the agent type, you need a [Cortex XDR ONE license](../../../learn-about-cortex-xdr/cortex-xdr-license-plan.md).

> **Note:** **Note**
>
> **Note:** * After the change, the agent uses the settings on the **Standard** tab of the profiles in its policy, instead of the **Targeted** tab. Before you change the agent type, review the Standard tab of each profile in the policy, so the endpoint gets the protection and settings you expect.
> * The **change agent type** action is only available when switching from a Targeted agent type to Standard. Switching from a Standard agent type to Targeted, or switching to or from a Cloud Optimized agent requires uninstalling the existing agent and deploying the new agent type using a fresh installer.
> **Note:** * Before you change the agent type, make sure the agent version is 9.4 or later. To change an AES standalone agent on version 9.3, uninstall it and then install a Targeted agent on version 9.4 or later.

### Change agent type from Targeted to Standard (full XDR)

#### Change the agent type from All Endpoints

1. Go to **Inventory** → **Endpoints** → **All Endpoints**.
2. Select one or more endpoints with the Targeted agent type, right-click, and select **Endpoint Control** → **Change agent type**.
3. Review the summary. It shows how many endpoints will change from Targeted to Standard, and how many can't be changed because of an incompatible agent type. Endpoints that can't be changed are skipped.
4. Click **Change**.

#### Change the agent type from the Action Center

1. Go to **Investigation & Response** → **Response** → **Action Center**, and click **New Action**.
2. Select **Change agent type**.
3. Select the target endpoints. Only endpoints that are eligible for the action are listed.
4. Review the action summary and confirm.

#### Track the change

To track the change, go to the **Action Center** and find the **Change agent type** action.
