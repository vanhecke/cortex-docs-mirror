---
description: Learn how to activate Cortex AES.
tags:
  - cortex-xsiam
  - cortex-xdr
  - cortex-xdr-3
  - cortex-cloud
  - cortex-cloud-runtime
  - cortex-cloud-posture
  - cortex-agentix
  - cortex-data-security
  - cortex-xsoar-8-saas
  - cortex-xsoar-8-on-prem
  - cortex-xpanse
  - cortex-aes
---

# Activate Cortex AES

When you purchase the standalone Agentic Endpoint Security (AES) license, you receive an activation email that directs you to Cortex Gateway, a centralized portal for activating and managing tenants, users, roles, and user groups. In Cortex Gateway, you activate Cortex AES in one of two ways:

* **Pair with an existing Cortex tenant**: Activate Cortex AES in your existing Cortex XDR or Cortex XSIAM tenant, and manage the AES module from there.
* **Activate a new AES tenant**: Activate a standalone Cortex AES tenant, and manage the AES module from inside it. You can pair it with a Cortex XDR or Cortex XSIAM tenant later.

{% hint style="info" %}
#### Note

If you purchased Cortex XDR ONE, which includes Agentic Endpoint Security, activate a Cortex XDR tenant instead. For more information, see [Activate Cortex XDR tenant](activate-cortex-xdr-tenant).
{% endhint %}

{% hint style="warning" %}
#### Prerequisite

* AES license and Cortex AES activation email
* Customer Support Portal (CSP) account with the Super User and Cortex User roles
* Account Admin in Cortex Gateway. To pair, you must also be an Account Admin of the support account that the Cortex XDR or Cortex XSIAM tenant belongs to.
{% endhint %}

<details>

<summary>CSP account and role details</summary>

You need to set up your CSP account. For more information, see [How to Create Your CSP User Account](https://knowledgebase.paloaltonetworks.com/KCSArticleDetail?id=kA10g000000ClNVCA0).

When you create a CSP account, you can set up two-factor authentication (2FA) to log into the CSP by using an Email, Okta Verify, or Google Authenticator (non-FedRAMP accounts). For more information, see [How to Enable a Third Party IdP](https://knowledgebase.paloaltonetworks.com/KCSArticleDetail?id=kA14u000000sZ8mCAE).

Your CSP account must have the following roles:

| Role        | Description                                                                                                                                                                                                                                                                                                                                                                                                                                                 |
| ----------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Super User  | <p>Your Customer Support Portal account must have the Super User role. The user who creates the account receives this role.<br><br>Use this role to sign in to Cortex Gateway for the first time. You then receive the initial Account Admin permissions required to activate Cortex AES.<br><br>In Cortex Gateway, you can activate new tenants, access existing tenants, and create and manage role-based access control (RBAC) for all your tenants.</p> |
| Cortex User | <p>You must be assigned the <strong>Cortex User</strong> role within the Customer Support Portal to ensure that user synchronization completes successfully during and after the activation process. Without this role assigned, activation fails.<br><br>NOTE: If adding users through the CSP, assign them the Cortex User role; otherwise, they won't appear in the Cortex Gateway or tenant user lists and will be blocked from using the tenant.</p>   |

Only an Account Admin can activate Cortex AES in Cortex Gateway. Other users see the activation options disabled.

</details>

## How to activate Cortex AES

1.  Log in to [Cortex Gateway](https://cortex-gateway.paloaltonetworks.com/signin/).

    You can also access the link from the activation email.
2. Enter your username and password or multi-factor authentication (if set up) by using your Customer Support Portal account credentials to sign in.
3.  In the **Available for Activation** section, locate the **AES** tile, and then click **Activate**.

    If you have more than one tenant available for activation, use the serial number from your activation email to identify the correct tile.
4. On the **Tenant Activation** page, select your Customer Support Portal account, and then click **Next**.
5.  Choose one of the following:

    * [Pair with an existing Cortex tenant](#pair-with-an-existing-cortex-tenant)
    * [Activate a new AES tenant](#activate-a-new-aes-tenant)

    <div data-gb-custom-block data-tag="hint" data-style="info" class="hint hint-info"><ul><li>Pairing requires an eligible Cortex XDR or Cortex XSIAM tenant.</li><li>To manage the AES module from your Cortex XDR or Cortex XSIAM tenant, choose <strong>Pair with an existing Cortex tenant</strong>. You can pair a standalone Cortex AES tenant later only if both tenants are in the same support account and region.</li></ul></div>

### Pair with an existing Cortex tenant

1.  Select the Cortex XDR or Cortex XSIAM tenant to pair with.

    When you pair, AES is hosted in the United States or Europe (Frankfurt), depending on where your Cortex XDR or Cortex XSIAM tenant is.

    The list shows the Cortex XDR or Cortex XSIAM tenants in all support accounts where you have permissions. You can't select grayed-out tenants. A **Paired** badge means that the tenant is already paired with AES or a Koi instance. A **No permissions** badge means that you don't have permission to pair the tenant. For help, contact the admin of that tenant.
2.  If a data sharing notice appears, review it and select each checkbox:

    | Notice                                                 | When it appears                                                                                          |
    | ------------------------------------------------------ | -------------------------------------------------------------------------------------------------------- |
    | **This tenant belongs to a different support account** | The tenant that you selected is in a different support account from the one that you selected in step 4. |
    | **Data will move between regions**                     | AES is hosted in a different region from the tenant that you selected.                                   |

    <div data-gb-custom-block data-tag="hint" data-style="info" class="hint hint-info"><p>Cross-region pairing isn't available for data residency regions, such as FedRAMP and government regions.</p></div>
3. Review and **agree to the terms and conditions of the Privacy policy, Terms of Use, and EULA**, and then click **Pair**.
4.  Wait for pairing to complete.

    The provisioning screen shows the progress. You don't need to stay on the page. If pairing fails, the provisioning screen shows the reason, and support is notified automatically.
5. Verify that the AES module is available. In your Cortex XDR or Cortex XSIAM tenant, select **Modules** → **Agentic Endpoint Security**.
6. Turn on the AES module in the Agent Settings profile of your endpoints. For more information, see After you pair for [Cortex XDR](broken-reference) or [Cortex XSIAM](broken-reference).

### Activate a new AES tenant

1. Define the following tenant settings:
   * **Tenant Name**: Enter a unique name across your company account, up to 59 characters.
   * **Region**: Select **United States - Americas** or **Europe (Frankfurt)**, the regions where AES is hosted. AES module data is processed in the region that you select. You can't change the region after you activate the tenant.
   * **Tenant Subdomain**: Enter the subdomain that's used to access the tenant directly: `https://<subdomain>xdr.<region>.paloaltonetworks.com`
2.  Review and **agree to the terms and conditions of the Privacy policy, Terms of Use, and EULA**, and then click **Activate**.

    To pair the tenant later, see [Pair Cortex AES for existing Cortex XDR customers](broken-reference) or [Pair Cortex AES for existing Cortex XSIAM customers](broken-reference).
3.  Wait for activation to complete.

    <div data-gb-custom-block data-tag="hint" data-style="info" class="hint hint-info"><p>Activation can take about an hour and does not require you to remain on the activation page. Cortex AES sends a notification to your email when the process is complete.</p></div>
4. From Cortex Gateway, in the **Available Tenants**, when hovering over the activated tenant, do the following:
   * Ensure that you can successfully access the tenant by clicking the Cortex AES tenant name (when the tenant is active).
   *   In the dialog box, view the tenant status, region, serial number, and license details.

       <div data-gb-custom-block data-tag="hint" data-style="info" class="hint hint-info"><p>If you want to change your tenant's name or the subdomain, on the right-hand side, click the ellipsis.</p><p>You can only change the subdomain once, and it cannot be undone.</p><p>After deleting the subdomain, you can reuse it after 7 days.</p></div>
5. Verify that the AES module is available. In your Cortex AES tenant, select **Modules** → **Agentic Endpoint Security**.
6. Enable and verify access to Cortex communication servers, storage buckets, and various resources in your firewall configuration. For more information, see [Enable access to required PANW resources](https://app.gitbook.com/s/cyIgISZgANJYkmLlnwdK/onboard-cortex-xdr/deployment-steps/activate-cortex-xdr/enable-access-to-required-panw-resources).
7. [Set up the Cortex AES tenant](broken-reference) to give users access, install agents, and turn on the AES module.
