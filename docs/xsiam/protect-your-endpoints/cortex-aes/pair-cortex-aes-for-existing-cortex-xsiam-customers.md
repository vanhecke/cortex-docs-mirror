# Pair Cortex AES for existing Cortex XSIAM customers

Path: Cortex XSIAM Documentation > Protect your endpoints > Agentic Endpoint Security module > Pair Cortex AES for existing Cortex XSIAM customers
Source: https://cortex-docs.paloaltonetworks.com/cortex-xsiam/protect-your-endpoints/cortex-aes/pair-cortex-aes-for-existing-cortex-xsiam-customers
Products: cortex-xsiam
Summary: Pair your Cortex AES tenant with an existing Cortex XSIAM tenant to manage the Agentic Endpoint Security module from Cortex XSIAM.
If you activated a standalone Cortex AES tenant, you can pair it with your Cortex XSIAM tenant later, from inside the Cortex AES tenant, to manage the AES module from your Cortex XSIAM tenant. After pairing, the AES module from your Cortex AES tenant appears in your Cortex XSIAM tenant.

> **Note:** #### Note
>
> **Note:** If you haven't activated Cortex AES yet, choose **Pair with an existing Cortex tenant** in Cortex Gateway instead. This option doesn't require both tenants to be in the same support account and region. For more information, see [Activate Cortex AES](activate-a-cortex-aes-tenant.md).

## Prerequisites

Before you pair the tenants, make sure that:

* The Cortex XSIAM tenant has Cortex XSIAM Enterprise, Cortex XSIAM Premium, or the Enterprise Runtime Security (XDR) add-on.
* The Cortex XSIAM tenant and the Cortex AES tenant are in the same Customer Support Portal account and the same region. You select both when you [activate the Cortex AES tenant](activate-a-cortex-aes-tenant.md), and you can't change them later. The region requirement applies to your Cortex tenants, not to where AES module data is processed.
* The Cortex XSIAM tenant isn't paired with another Cortex AES tenant.
* You're an Instance Administrator on both tenants.

> **Warning:** #### Important
>
> **Warning:** Pair before you set up the Cortex AES tenant. You can pair a Cortex AES tenant only once. Pairing doesn't transfer configuration or data from the Cortex AES tenant, and agents that you install from the Cortex AES tenant stop running the AES module after you pair.

## Pair the tenants

1. Sign in to your Cortex AES tenant, and select **Settings** → **Configurations** → **General** → **Server Settings**.
2.  In the **AES Module Pairing** section, select your Cortex XSIAM tenant from **Paired tenant selector**, and click **Pair tenant**.

    Each tenant in the list shows its tenant type, tenant ID, and tenant URL. You can't select tenants in a different region from your Cortex AES tenant.
3.  Review the tenant type, URL, ID, and region of your Cortex XSIAM tenant, and click **Confirm pairing**.

    A message confirms that the pairing request was sent. If your Cortex XSIAM tenant is already paired with another Cortex AES tenant, an error message appears. Select a different tenant or contact support.

Pairing can take up to 1 hour. While pairing is in progress, the **Agentic Endpoint Security** page in your Cortex XSIAM tenant shows that your environment is being prepared. When pairing is complete, refresh the page to see the AES module. If the page still shows that your environment is being prepared after 1 hour, contact support.

> **Note:** After pairing, the AES module remains in your Cortex AES tenant and shows that pairing is in progress. This is a known issue. Manage the AES module from your Cortex XSIAM tenant.

## After you pair

To run the AES module on your Standard agents, set **AES run-mode** to **Enabled** on the **Standard** tab of the Agent Settings profile, and apply the profile to your endpoints. For more information, see [Set up agent settings profiles](../endpoint-security/install-and-manage-endpoints/set-up-endpoint-protection/set-up-endpoint-profiles-and-exception-rules/set-up-agent-settings-profiles.md).

> **Note:** #### Note
>
> **Note:** If you paired a standalone Cortex AES tenant, agents that you installed from the Cortex AES tenant before pairing no longer run the AES module, but they still appear in the Cortex AES tenant. Uninstall these agents from your endpoints.
