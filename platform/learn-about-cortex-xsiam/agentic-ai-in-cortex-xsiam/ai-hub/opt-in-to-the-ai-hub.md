# Opt in to the AI Hub
> Administrators can enable advanced frontier AI models in Cortex through the AI Hub.
Applies to: XSIAM XDR CLOUD-PM CLOUD-RT AGENTIX
src: cortex-xsiam/learn-about-cortex-xsiam/agentic-ai-in-cortex-xsiam/ai-hub/opt-in-to-the-ai-hub, cortex-xdr/learn-about-cortex-xdr/agentic-ai-in-cortex-xdr/ai-hub/opt-in-to-the-ai-hub, cortex-cloud-posture-management/get-started/agentic-ai-in-cortex-cloud/ai-hub/opt-in-to-the-ai-hub, cortex-cloud-runtime-security/get-started/agentic-ai-in-cortex-cloud/ai-hub/opt-in-to-the-ai-hub, cortex-agentix/learn-about-cortex-agentix/agentic-ai-in-cortex-agentix/ai-hub/opt-in-to-the-ai-hub

[only XSIAM XDR CLOUD-PM CLOUD-RT]

The procedure for opting in to the AI Hub depends on whether your tenant is in a region that previously did not have an option for LLM features or in a supported local region. For supported local regions, it also depends on whether the Agents & LLM Experience is already enabled.

[/only]

[only AGENTIX]

The procedure for opting in to the AI Hub depends on whether your tenant currently has the Agents & LLM Experience already enabled.

[/only]

**Note:**
**NOTE:** These procedures apply only to tenants located outside the EU and US regions. Tenants in the EU and US regions have automatic access to frontier models.

### Before you begin

* Ensure that you have administrator permissions for the tenant.
* Review the [Operational impact](../../agentic-ai-in-cortex-xsiam.md).
* (Optional) Pause or wait for any running agentic response operations in your tenant to finish before enabling.

[only XSIAM XDR CLOUD-PM CLOUD-RT]

### Enable frontier models in a region without previous LLM features

In these regions, enabling the Agents & LLM Experience and opting in to frontier models is a single action.

[/only]

[only AGENTIX]

### Enable the Agents & LLM Experience and opt in to AI Hub

This procedure applies if you did not previously have the Agents & LLM Experience enabled, including for new tenants. Enabling the Agents & LLM Experience and opting in to frontier models is a single action.

[/only]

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

[only XSIAM XDR CLOUD-PM CLOUD-RT]

### Opt in to the AI Hub when the Agents & LLM Experience is disabled and the tenant is in region with supported local models

1. Go to **Settings > Configuration > General > Server Settings > AI Configuration**.
2. Turn on the **Agents & LLM Experience** toggle.
3. If the **Leverage advanced models** and **Local model configuration** options appear, select **Leverage advanced models**.
4. In **Region**, select **United States** or **Europe**.
5. Scroll to the bottom of the terms to proceed with confirmation.
6. Select the checkbox to confirm you understand the terms.
7. Click **Confirm**.

[/only]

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

[only XSIAM XDR CLOUD-PM AGENTIX]

\

[/only]
