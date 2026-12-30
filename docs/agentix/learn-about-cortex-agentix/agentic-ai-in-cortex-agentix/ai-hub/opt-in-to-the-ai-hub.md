# Opt in to the AI Hub

Path: Cortex AgentiX Documentation > Learn about Cortex AgentiX > Agentic AI in Cortex AgentiX > AI Hub > Opt in to the AI Hub
Source: https://cortex-docs.paloaltonetworks.com/cortex-agentix/learn-about-cortex-agentix/agentic-ai-in-cortex-agentix/ai-hub/opt-in-to-the-ai-hub
Products: cortex-agentix
Summary: Administrators can enable advanced frontier AI models in Cortex AgentiX through the AI Hub.
The procedure for opting in to the AI Hub depends on whether your tenant currently has the Agents & LLM Experience already enabled.

> **Note:** **NOTE:** These procedures apply only to tenants located outside the EU and US regions. Tenants in the EU and US regions have automatic access to frontier models.

### Before you begin

* Ensure that you have administrator permissions for the tenant.
* Review the [Operational impact](../../agentic-ai-in-cortex-agentix.md).
* (Optional) Pause or wait for any running agentic response operations in your tenant to finish before enabling.

### Enable the Agents & LLM Experience and opt in to AI Hub

This procedure applies if you did not previously have the Agents & LLM Experience enabled, including for new tenants. Enabling the Agents & LLM Experience and opting in to frontier models is a single action.

1. Go to **Settings > Configuration > General > Server Settings > AI Configuration**.
2. Turn on the **Agents & LLM Experience** toggle.
3. In **Region**, select **United States** or **Europe**.
4. Scroll to the bottom of the consent form to proceed with confirmation.
5. Select the checkbox to confirm you understand the terms.
6. Click **Confirm**.

### Opt in to the AI Hub when the Agents & LLM Experience is already enabled

1. Go to **Settings > Configuration > General > Server Settings > AI Configuration**.
2. Under **Agents & LLM Experience**, click **Get advanced AI**.
3. In **Region**, select **United States** or **Europe**.
4. Scroll to the bottom of the consent form to proceed with confirmation.
5. Select the checkbox to confirm you understand the terms.
6. Click **Confirm**.

### Use local models

If you currently have the Agents & LLM Experience enabled and your organization requires data to remain strictly within your region, you can continue to use local models without any configuration steps.

For new tenants created after November 1, 2026, contact Customer Support to request local model access. After Customer Support enables local model access for your tenant, you can select **Local model configuration** instead of opting in to the AI Hub.

* Go to **Settings > Configuration > General > Server Settings > AI Configuration**.
* Turn on the **Agents & LLM Experience** toggle.
* If the **Leverage advanced models** and **Local model configuration** options appear, select **Local model configuration.**

### After you opt in to the AI Hub

The following changes appear in **AI Configuration**:

* The confirmation message **You're all set: Frontier AI models are now available** appears.
* An **Advanced AI** enabled tag with a checkmark icon appears next to **Agents & LLM Experience**.
* A **Region** option appears under **Agents & LLM Experience**. To change the region later, select **United States** or **Europe**, and then click **Save**. AI features may be briefly affected during the region change.
* The **Get advanced AI** button no longer appears.

When advanced models are enabled through the AI Hub, the change is recorded in the audit log.

\
