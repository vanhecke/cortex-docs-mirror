---
description: >-
  Activate a Cortex AgentiX tenant through Cortex Gateway and configure its
  name, region, and subdomain.
tags:
  - cortex-agentix
  - cortex-xsiam
  - cortex-xdr
  - cortex-xdr-3
  - cortex-cloud
  - cortex-cloud-runtime
  - cortex-cloud-posture
  - cortex-data-security
  - cortex-xsoar-8-saas
  - cortex-xsoar-8-on-prem
  - cortex-xpanse
---

# Activate Cortex AgentiX

Log in to Cortex Gateway to activate a tenant. After activation, you can access the tenant. You must repeat this task for each tenant if you have multiple tenants. The activation process involves accessing Cortex Gateway, activating the tenant, and then accessing the tenant's resources.

{% hint style="warning" %}
### Prerequisites

* The Cortex AgentiX activation email.
*   A Customer Support Portal (CSP) account.

    You need to set up your CSP account. For more information, see [How to Create Your CSP User Account](https://knowledgebase.paloaltonetworks.com/KCSArticleDetail?id=kA10g000000ClNVCA0).

    When you create a CSP account, you can set up two-factor authentication (2FA) to log into the CSP by using an Email, Okta Verify, or Google Authenticator (non-FedRAMP accounts). For more information, see [How to Enable a Third Party IdP](https://knowledgebase.paloaltonetworks.com/KCSArticleDetail?id=kA14u000000sZ8mCAE).
*   The following roles assigned in the CSP:

    | Role        | Description                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  |
    | ----------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
    | Super User  | <p>Your Customer Support Portal account must have the Super User role. The user who creates the account receives this role.</p><p>Use this role to sign in to Cortex Gateway for the first time. You then receive the initial Account Admin permissions required to activate the Cortex AgentiX tenant.</p><p>In Cortex Gateway, you can activate new tenants, access existing tenants, and create and manage role-based access control (RBAC) for all your tenants.</p>                                                                                                     |
    | Cortex User | <p>You must be assigned the <strong>Cortex User</strong> role within the Customer Support Portal to ensure that user synchronization completes successfully during and after the activation process. Without this role assigned, activation fails.</p><div data-gb-custom-block data-tag="hint" data-style="info" class="hint hint-info"><h3>Note</h3><p>If adding users through the Customer Support Portal, assign them the Cortex User role; otherwise, they won't appear in the Cortex Gateway or tenant user lists and will be blocked from using the tenant.</p></div> |
{% endhint %}

**How to activate Cortex AgentiX**

1.  Log in to [Cortex Gateway](https://cortex-gateway.paloaltonetworks.com/signin/).

    You can also access the link from the activation email.
2.  Enter your username and password, or use multi-factor authentication (if set up) by using your Customer Support Portal account credentials to sign in.

    After you sign in, you can view the following:

    * If you are a CSP Account Admin, you can see tenants allocated to your CSP account and ready for activation. After activation, you cannot move your tenant to a different CSP account.
    * Tenant details such as license type, number of endpoints, and purchase date.
    * Tenants that were activated and are now available. If you have more than one Customer Support Portal account, the tenants are displayed according to the Customer Support Portal account name.
3. In the **Available for Activation** section, use the serial number to locate the tenant that needs activation, and then click **Activate**.
4.  On the **Tenant Activation** page, define the following:

    | Parameter        | Description                                                                                                                                                                                                       |
    | ---------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
    | Tenant Name      | Enter the name of the tenant. Use a unique name across your company account up to 59 characters long.                                                                                                             |
    | Region           | Geographic location where your tenant will be hosted.                                                                                                                                                             |
    | Tenant Subdomain | <p>DNS record associated with your tenant. Enter a name that will be used to access the tenant directly using the full URL:</p><p><code>https://&#x3C;subdomain>xdr.&#x3C;region>.paloaltonetworks.com</code></p> |
5.  Review and **agree to the terms and conditions of the Privacy Policy, Terms of Use, and EULA**, and then **activate** your tenant.

    <div data-gb-custom-block data-tag="hint" data-style="info" class="hint hint-info"><p>Activation can take about an hour and does not require you to remain on the activation page. Cortex AgentiX sends a notification to your email when the process is complete.</p></div>
6. After activation, in Cortex Gateway, in the **Available Tenants** section, when hovering over the activated tenant, do the following:
   * Ensure that you can successfully access the tenant by clicking the Cortex AgentiX tenant name (when the tenant is active).
   *   In the dialog box, view the tenant status, region, serial number, and license details.

       <div data-gb-custom-block data-tag="hint" data-style="info" class="hint hint-info"><p>If you want to change your tenant's name, the subdomain, or activate a development tenant (subject to license), on the right-hand side, click the ellipsis.</p><p>You can only change the subdomain once, and it cannot be undone.</p><p>After deleting the subdomain, you can reuse it after 7 days.</p></div>
7. Enable access to Palo Alto Networks resources in your firewall. See [Enable access to Palo Alto Networks resources](https://app.gitbook.com/s/ocwvgxtzkvBHMLbPsZuG/onboard-cortex-agentix/deployment-steps/activate-cortex-agentix/enable-access-to-palo-alto-networks-resources).
