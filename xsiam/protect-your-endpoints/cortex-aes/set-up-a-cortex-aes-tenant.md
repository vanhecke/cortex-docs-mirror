---
description: >-
  Set up your Cortex AES tenant to deploy Targeted agents and manage the Agentic
  Endpoint Security module.
tags:
  - cortex-xsiam
---

# Set up a Cortex AES tenant

After you [activate your Cortex AES tenant](activate-a-cortex-aes-tenant), set it up to give users access, install Targeted agents on your endpoints, and turn on the Agentic Endpoint Security (AES) module. You do all the steps on this page in your Cortex AES tenant, not in your Cortex XSIAM tenant.

{% hint style="warning" %}
#### Important

If you want to manage the AES module from your Cortex XSIAM tenant, [pair the Cortex AES tenant with your Cortex XSIAM tenant](pair-cortex-aes-for-existing-cortex-xsiam-customers) instead of setting it up. Pairing doesn't transfer configuration or data from the Cortex AES tenant, and agents that you install from the Cortex AES tenant stop running the AES module after you pair.
{% endhint %}

In a Cortex AES tenant, you can install only Targeted agents, from a **Standalone** installation package, and Agent Settings is the only endpoint profile type.

## Step 1: Give users access

In your Cortex AES tenant, assign each user one of the following predefined roles. For more information, see [Assign user roles and groups](https://app.gitbook.com/s/cyIgISZgANJYkmLlnwdK/onboard-cortex-xdr/deployment-steps/set-up-users-and-roles/assign-user-roles-and-groups).

| Role                   | Access                                                                     |
| ---------------------- | -------------------------------------------------------------------------- |
| Viewer                 | View all Agentic Endpoint Security pages, except **Settings**.             |
| Security Admin         | View and edit all Agentic Endpoint Security pages, except **Settings**.    |
| Instance Administrator | View and edit all Agentic Endpoint Security pages, including **Settings**. |

## Step 2: Install Targeted agents

1. In your Cortex AES tenant, [create an installation package](https://app.gitbook.com/s/cyIgISZgANJYkmLlnwdK/protect-your-endpoints/install-and-manage-endpoints/create-an-agent-installation-package). Select the **Standalone** package type. The package installs the Targeted agent type, which requires Cortex XDR agent 9.4 or later.
2. [Deploy the installation package](https://app.gitbook.com/s/cyIgISZgANJYkmLlnwdK/onboard-cortex-xdr/deployment-steps/install-cortex-xdr-agents/deploy-agent-installation-packages) on your Windows, macOS, and Linux endpoints.

## Step 3: Turn on the AES module

1. In your Cortex AES tenant, select **Inventory** → **Endpoints** → **Policy Management** → **Prevention** → **Profiles**, and create or edit an Agent Settings profile.
2. On the **Targeted** tab, set **AES run-mode** to **Enabled**. For more information, see [Set up agent settings profiles](https://app.gitbook.com/s/cyIgISZgANJYkmLlnwdK/protect-your-endpoints/install-and-manage-endpoints/set-up-endpoint-protection/set-up-endpoint-profiles-and-exception-rules/set-up-agent-settings-profiles#settings-by-agent-type).
3. [Apply the profile to your endpoints](https://app.gitbook.com/s/cyIgISZgANJYkmLlnwdK/protect-your-endpoints/install-and-manage-endpoints/set-up-endpoint-protection/apply-profiles-to-endpoints) in a prevention policy rule.

The change takes effect on each endpoint at its next check-in.

## Step 4: Manage the AES module

In your Cortex AES tenant, select **Modules** → **Agentic Endpoint Security** to manage policies, discovered software, and findings in the AES module. For more information, see [Agentic Endpoint Security with Koi](https://docs.koi.ai/).
