# Activate a Cortex Sovereign Cloud tenant

Path: Cortex Gateway > Activate a tenant > Activate a Cortex Sovereign Cloud tenant
Source: https://cortex-docs.paloaltonetworks.com/gateway-guide/activate-a-tenant/activate-a-cortex-sovereign-cloud-tenant
Products: cortex-xsiam, cortex-xdr, cortex-cloud, cortex-agentix
Cortex Sovereign Cloud is a specialized platform deployment designed to meet strict digital sovereignty requirements within the European Union, including the EU Cloud Sovereignty Framework, NIS2, and DORA.

While standard commercial cloud architectures often rely on global operational and support models, highly regulated industries such as healthcare, financial services, the public sector, and critical infrastructure require stronger guarantees for sensitive telemetry data.

Cortex Sovereign Cloud addresses these requirements by integrating Google Cloud’s Sovereign Controls with an independent regional trust custodian. This ensures that all data is stored, processed, and accessed exclusively within the European Union.

**Key Differentiators**

* Enforceable data boundaries: Ensures all data residency and operational activities remain strictly within the EU.
* External key custody: Customers maintain absolute control over encryption keys, ensuring they are managed outside the control of the cloud and service providers.
* Independent audit visibility: Provides granular oversight and auditability of administrative and subprocessor access to the environment.

> **Warning:** ### Prerequisite
>
> **Warning:** * The product activation email.
> *   A Customer Support Portal (CSP) account.\
> **Warning:** You need to set up your CSP account. For more information, see[ How to Create Your CSP User Account](https://knowledgebase.paloaltonetworks.com/KCSArticleDetail?id=kA10g000000ClNVCA0).
>
> **Warning:** When you create a CSP account, you can set up two-factor authentication (2FA) to log into the CSP by using an Email, Okta Verify, or Google Authenticator (non-FedRAMP accounts). For more information, see[ How to Enable a Third Party IdP](https://knowledgebase.paloaltonetworks.com/KCSArticleDetail?id=kA14u000000sZ8mCAE).
> *   The following roles assigned in the CSP:
>
> **Warning:** | Role        | Description                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  |
> | ----------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
> **Warning:** | Super User  | Your Customer Support Portal account must have the Super User role. The user who creates the account receives this role.
Use this role to sign in to Cortex Gateway for the first time. You then receive the initial Account Admin permissions required to activate the Cortex AgentiX tenant.
In Cortex Gateway, you can activate new tenants, access existing tenants, and create and manage role-based access control (RBAC) for all your tenants.
                                                                                                     |
> | Cortex User | You must be assigned the **Cortex User** role within the Customer Support Portal to ensure that user synchronization completes successfully during and after the activation process. Without this role assigned, activation fails.
> **Note:**
> NoteIf adding users through the Customer Support Portal, assign them the Cortex User role; otherwise, they won't appear in the Cortex Gateway or tenant user lists and will be blocked from using the tenant.
 |
> **Warning:** * A valid Sovereign Cloud add-on license.
> * A Google Cloud KMS External Key Resource ID located in europe-west3.

#### How to activate a Cortex Sovereign Cloud tenant

1. Log in to Cortex Gateway.\
   You can also access the link from the activation email.
2. Enter your username and password or multi-factor authentication (if set up) by using your Customer Support Portal account credentials to sign in.\
   After you sign in, you can view the following:\
   If you are a CSP Account Admin, you can see tenants allocated to your CSP account and ready for activation. After activation, you cannot move your tenant to a different CSP account.
   * If you are a CSP Account Admin, you can see tenants allocated to your CSP account and ready for activation. After activation, you cannot move your tenant to a different CSP account.
   * Tenant details such as license type, number of endpoints, and purchase date.
   * Tenants that were activated and are now available. If you have more than one Customer Support Portal account, the tenants are displayed according to the Customer Support Portal account name.
3. In the **Available for Activation** section, locate your sovereign-licensed tenant and click **Activate**.
4. On the **Tenant Activation** page, define the following:

| Parameter | Description |
| --- | --- |
| Tenant Name | Enter the name of the tenant. Use a unique name across your company account up to 59 characters long. |
| Region | Select Germany (europe-west3). For sovereign accounts, all other regions are disabled to ensure compliance. |

                                                                                                           |
| Tenant Subdomain | DNS record associated with your tenant. Enter a name that will be used to access the tenant directly using the full URL:
`https://..paloaltonetworks.com`

 |

5. Configure Sovereign Cloud Encryption (EKM).
6.  Enter your EKM Key Resource Name in the following format:\
    `projects/[PROJECT_ID]/locations/europe-west3/keyRings/[KEYRING_ID]/cryptoKeys/[KEY_ID]`

    > **Note:**
> NoteThe Gateway will validate this path. Ensure the location is exactly `europe-west3`.

7. Review the Privacy Policy and EULA, then click **Activate**.\
   Upon submission, the tenant status changes to **Pending Sovereign Cloud Approval**.\
   The regional trust custodian will perform an internal security review. This process can take up to three days. The Gateway backend polls for approval every 5 minutes.
8. Once authorized, Cortex finalizes provisioning. You will receive an email when the status changes to **Active**.\
   If rejected, the UI will display the failure reason. You can re-enter a new EKM key string to restart the process.
9. Once active, verify you can access the tenant via Cortex Gateway and ensure your firewall allows access to required regional resources.
