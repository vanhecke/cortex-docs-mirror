---
description: >-
  Pair your Cortex AES tenant with an existing Cortex XDR tenant to manage the
  Agentic Endpoint Security module from Cortex XDR.
tags:
  - cortex-xdr
---

# Pair Cortex AES for existing Cortex XDR customers

If you activated a standalone Cortex AES tenant, you can pair it with your Cortex XDR tenant later, from inside the Cortex AES tenant, to manage the AES module from your Cortex XDR tenant. After pairing, the AES module from your Cortex AES tenant appears in your Cortex XDR tenant.

{% hint style="info" %}
#### Note

* If you haven't activated Cortex AES yet, choose **Pair with an existing Cortex tenant** in Cortex Gateway instead. This option doesn't require both tenants to be in the same support account and region. For more information, see [Activate Cortex AES](activate-a-cortex-aes-tenant).
* If you purchased Cortex XDR ONE, you don't need to pair. The AES module is already included in your Cortex XDR tenant.
{% endhint %}

## Prerequisites

Before you pair the tenants, make sure that:

* The Cortex XDR tenant and the Cortex AES tenant are in the same Customer Support Portal account and the same region. You select both when you [activate the Cortex AES tenant](activate-a-cortex-aes-tenant), and you can't change them later. The region requirement applies to your Cortex tenants, not to where AES module data is processed.
* The Cortex XDR tenant isn't paired with another Cortex AES tenant.
* You're an Instance Administrator on both tenants.

{% hint style="warning" %}
#### Important

Pair before you set up the Cortex AES tenant. You can pair a Cortex AES tenant only once. Pairing doesn't transfer configuration or data from the Cortex AES tenant, and agents that you install from the Cortex AES tenant stop running the AES module after you pair.
{% endhint %}

## Pair the tenants

1. Sign in to your Cortex AES tenant, and select **Settings** → **Configurations** → **General** → **Server Settings**.
2.  In the **AES Module Pairing** section, select your Cortex XDR tenant from **Paired tenant selector**, and click **Pair tenant**.

    Each tenant in the list shows its tenant type, tenant ID, and tenant URL. You can't select tenants in a different region from your Cortex AES tenant.
3.  Review the tenant type, URL, ID, and region of your Cortex XDR tenant, and click **Confirm pairing**.

    A message confirms that the pairing request was sent. If your Cortex XDR tenant is already paired with another Cortex AES tenant, an error message appears. Select a different tenant or contact support.

Pairing can take up to 1 hour. While pairing is in progress, the **Agentic Endpoint Security** page in your Cortex XDR tenant shows that your environment is being prepared. When pairing is complete, refresh the page to see the AES module. If the page still shows that your environment is being prepared after 1 hour, contact support.

{% hint style="info" %}
After pairing, the AES module remains in your Cortex AES tenant and shows that pairing is in progress. This is a known issue. Manage the AES module from your Cortex XDR tenant.
{% endhint %}

## After you pair

To run the AES module on your agents, set **AES run-mode** to **Enabled** in the Agent Settings profile, on the **Standard** tab for Standard agents or the **Targeted** tab for Targeted agents, and apply the profile to your endpoints. For more information, see [Set up agent settings profiles](../../install-and-manage-endpoints/set-up-endpoint-protection/set-up-endpoint-profiles-and-exception-rules/set-up-agent-settings-profiles#settings-by-agent-type).

{% hint style="info" %}
#### Note

If you paired a standalone Cortex AES tenant, agents that you installed from the Cortex AES tenant before pairing no longer run the AES module, but they still appear in the Cortex AES tenant. Uninstall these agents from your endpoints.
{% endhint %}
