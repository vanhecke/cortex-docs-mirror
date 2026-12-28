---
description: Learn how to activate your Cortex XSOAR tenant.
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
---

# Activate Cortex XSOAR tenant

To activate a Cortex XSOAR tenant, you need to log into Cortex Gateway, which is a centralized portal for activating and managing tenants, users, roles, and user groups. After activating the tenant you can then access the tenant. You must repeat this task for each tenant if you have multiple tenants. The activation process includes accessing the Cortex Gateway, activating the tenant, and then accessing the tenant.

Before you begin, ensure that you have the following:

* The Cortex XSOAR activation email.
*   A Customer Support Portal (CSP) account.

    You need to set up your CSP account. For more information, see [How to Create Your CSP User Account](https://knowledgebase.paloaltonetworks.com/KCSArticleDetail?id=kA10g000000ClNVCA0).

    When you create a CSP account, you can set up two-factor authentication (2FA) to log into the CSP by using an Email, Okta Verify, or Google Authenticator (non-FedRAMP accounts). For more information, see [How to Enable a Third Party IdP](https://knowledgebase.paloaltonetworks.com/KCSArticleDetail?id=kA14u000000sZ8mCAE).
*   The following roles assigned in the CSP:

    | Role        | Description                                                                                                                                                                                                                                                                                                                                                                                                                                            |
    | ----------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
    | Super User  | Your Customer Support Portal account must have the Super User role. The user who creates the account receives this role. Use this role to sign in to Cortex Gateway for the first time. You then receive the initial Account Admin permissions required to activate the Cortex XSOAR tenant. In Cortex Gateway, you can activate new tenants, access existing tenants, and create and manage role-based access control (RBAC) for all your tenants.    |
    | Cortex User | <p>You must be assigned the <strong>Cortex User</strong> role within the Customer Support Portal to ensure that user synchronization completes successfully during and after activation. Without this role, activation fails.</p><div data-gb-custom-block data-tag="hint" data-style="info" class="hint hint-info"><h3>Note</h3><p>If adding users through the CSP, assign the Cortex User role. Otherwise, users cannot access the tenant.</p></div> |

How to activate Cortex XSOAR

1.  Log in to Cortex Gateway.

    You can also access the link from the activation email.
2.  Enter your username and password or multi-factor authentication (if set up) by using your CSP account credentials to sign in.

    After you are signed in, you can view the following:

    * If you are a CSP Account Admin, you can see tenants allocated to your CSP account and ready for activation. After activation, you cannot move your tenant to a different CSP account.
    * Tenant details such as license type, status, and serial number.
    * Tenants that were activated and are now available. If you have more than one CSP account, the tenants are displayed according to the CSP account name.
3.  In the **Available for Activation** section, use the serial number to locate the tenant that needs activation, and then click **Activate as SAAS**.

    If you want to install On-prem instead, download the install package. For more information, see [Cortex XSOAR installation](https://app.gitbook.com/s/NBEz35I5ZqlnkLYL5X92/onboard-cortex-xsoar/cortex-xsoar-installation).

    <div data-gb-custom-block data-tag="hint" data-style="info" class="hint hint-info"><p>When you activate, a production tenant is first activated. After activation, you can set up a development tenant (subject to your license).</p></div>
4.  In the **Activate XSOAR 8** dialog box, select **Start Fresh**.

    If you are migrating from Cortex XSOAR 6, select **Migrate your tenant**. When activated, this option starts the migration process. For more information, see [Migrate from Cortex XSOAR 6 to 8 using the migration wizard](https://app.gitbook.com/s/nPfgrPjdRQBvgLTOrM8C/cortex-xsoar-8-saas-migration/migrate-from-cortex-xsoar-6-to-cortex-xsoar-8-saas-using-the-pre-migration-and-migration-wizard).
5.  On the **Tenant Activation** page, define the following:

    | Parameter        | Description                                                                                                                                                                                                                                  |
    | ---------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
    | Tenant Name      | Enter the name of the tenant. Use a unique name across your company account up to 59 characters long.                                                                                                                                        |
    | Region           | Geographic location of your tenant. For a list of supported regions, see [Supported host regions](https://app.gitbook.com/s/gHZkkpS9tCAU2tRJlYSx/onboard-cortex-xsoar/deployment-steps/step-1-activate-cortex-xsoar/supported-host-regions). |
    | Tenant Subdomain | DNS record associated with your tenant. Enter a name that will be used to access the tenant directly using the full URL: `https://<subdomain>crtx.<region>.paloaltonetworks.com`                                                             |
6.  Review and **agree to the terms and conditions of the Privacy policy, Terms of Use, and EULA** , and then **Activate** your tenant.

    <div data-gb-custom-block data-tag="hint" data-style="info" class="hint hint-info"><p>Activation can take about an hour and does not require you to remain on the activation page. Cortex XSOAR sends a notification to your email when the process is complete.</p></div>
7.  When the tenant is active, ensure you can access the tenant by clicking the Cortex XSOAR tenant name.

    When hovering over the activated tenant, you can see the tenant's status, region, serial number, and license details.

    <div data-gb-custom-block data-tag="hint" data-style="info" class="hint hint-info"><p>If you want to change your tenant's name, the subdomain, or activate a development tenant (subject to license), click the ellipsis on the right.</p><p>You can only change the subdomain once. This cannot be undone.</p><p>After deleting a subdomain, you can reuse it after 7 days.</p></div>
8. Subject to your license, activate your development tenant.
   1.  Hover over the activated tenant, and on the right-hand side, click the ellipsis and then click **Activate Dev Tenant**.

       ![](https://3297805515-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FSqEFcjERpi4JSgB9LjVw%2Fuploads%2Fgit-blob-975d2e055d9089ff8769f266a738ed2dcb1fb83a%2Fabb1f113194b51b481637ae5361a52a9c01a4c3b9879c223b29b4a49809c46ac.png?alt=media)
   2.  Define the development tenant name, region, and subdomain.

       After the development tenant is activated, you can set up a remote repository. For more information, see [Set up a remote repository](https://app.gitbook.com/s/gHZkkpS9tCAU2tRJlYSx/onboard-cortex-xsoar/deployment-steps/step-3.-set-up-a-remote-repository).
   3. Enable access to Palo Alto Networks resources in your firewall. See [Enable access to Palo Alto Networks resources](https://app.gitbook.com/s/gHZkkpS9tCAU2tRJlYSx/onboard-cortex-xsoar/deployment-steps/step-1-activate-cortex-xsoar/enable-access-to-palo-alto-networks-resources).
