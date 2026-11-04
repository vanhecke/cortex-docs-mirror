---
description: >-
  Administrators can enable advanced frontier AI models in Cortex XSIAM through
  the AI Hub.
---

# Opt in to the AI Hub

The procedure for opting in to the AI Hub depends on whether your tenant is in a region that previously did not have an option for LLM features or in a supported local region. For supported local regions, it also depends on whether the Agents & LLM Experience is already enabled.

{% hint style="info" %}
**NOTE:** These procedures apply only to tenants located outside the EU and US regions. Tenants in the EU and US regions have automatic access to frontier models.
{% endhint %}

### Before you begin

* Ensure that you have administrator permissions for the tenant.
* Review the [Operational impact](..#operational-impact).
* (Optional) Pause or wait for any running agentic response operations in your tenant to finish before enabling.

### Enable frontier models in a region without previous LLM features

In these regions, enabling the Agents & LLM Experience and opting in to frontier models is a single action.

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

#### Enable the Agents & LLM Experience in a supported local region

Use this procedure if your tenant is in a supported local region and the Agents & LLM Experience is currently disabled.

If your organization requires data to remain strictly within your region, contact Customer Support to request local model access before you start this procedure. After Customer Support enables local model access for your tenant, you can select **Local model configuration** in step 3 to enable the Agents & LLM Experience with local models instead of opting in to the AI Hub.

1. Go to **Settings > Configuration > General > Server Settings > AI Configuration**.
2. Turn on the **Agents & LLM Experience** toggle.
3. If the **Leverage advanced models** and **Local model configuration** options appear, select **Leverage advanced models**.
4. In **Region**, select **United States** or **Europe**.
5. Scroll to the bottom of the terms to proceed with confirmation.
6. Select the checkbox to confirm you understand the terms.
7. Click **Confirm**.

### After you opt in to the AI Hub

The following changes appear in **AI Configuration**:

* The confirmation message **You're all set: Frontier AI models are now available** appears.
* An **Advanced AI** enabled tag with a checkmark icon appears next to **Agents & LLM Experience**.
* A **Region** option appears under **Agents & LLM Experience**. To change the region later, select **United States** or **Europe**, and then click **Save**. AI features may be briefly affected during the region change.
* The **Get advanced AI** button no longer appears.

When advanced models are enabled through the AI Hub, the change is recorded in the audit log.

\
<br>

<br>
