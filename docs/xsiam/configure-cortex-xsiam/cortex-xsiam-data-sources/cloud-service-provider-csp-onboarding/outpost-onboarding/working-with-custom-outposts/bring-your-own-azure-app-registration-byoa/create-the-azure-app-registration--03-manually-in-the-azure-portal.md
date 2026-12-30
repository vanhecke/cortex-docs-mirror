# Create the Azure app registration

Path: Cortex XSIAM Documentation > Configure Cortex XSIAM > Cortex XSIAM Data Sources and Connectors > Cloud service provider (CSP) onboarding > Outpost onboarding > Working with custom outposts > Bring your own Azure app registration (BYOA) > Create the Azure app registration
Source: https://cortex-docs.paloaltonetworks.com/cortex-xsiam/configure-cortex-xsiam/cortex-xsiam-data-sources/cloud-service-provider-csp-onboarding/outpost-onboarding/working-with-custom-outposts/bring-your-own-azure-app-registration-byoa/create-the-azure-app-registration
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-runtime-security/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/outpost-onboarding/working-with-custom-outposts/bring-your-own-azure-app-registration-byoa/create-the-azure-app-registration
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-posture-management/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/outpost-onboarding/working-with-custom-outposts/bring-your-own-azure-app-registration-byoa/create-the-azure-app-registration
Source: https://cortex-docs.paloaltonetworks.com/cortex-xdr/configure-cortex-xdr/cortex-xdr-data-sources/cloud-service-provider-csp-onboarding/outpost-onboarding/working-with-custom-outposts/bring-your-own-azure-app-registration-byoa/create-the-azure-app-registration
Source: https://cortex-docs.paloaltonetworks.com/data-security-documentation/onboard-and-configure/csp-onboarding/outpost-onboarding/working-with-custom-outposts/bring-your-own-azure-app-registration-byoa/create-the-azure-app-registration
Applies to: Cortex XSIAM, Cortex Cloud, Cortex XDR, Cortex Data Security
Products: cortex-xsiam, data-ingestion, onboarding
Summary: For Azure outposts with your own app registration (BYOA): create the Entra ID app registration and its service principal, with the shell script or in the Azure portal, and record the IDs for the wizar
Part: 3 of 3

## Manually in the Azure portal

This procedure is the manual alternative to the shell helper script approach, [Create app registration and scanner identities with a shell script](the-shell-script-for-azure-app-registration.md). You create the app registration, capture its identifiers, and add the Terraform runner as an owner by working through the Azure portal screens.

> **Note:** **Note:** The shell script is the preferred path because it completes the same actions in a single command and prevents the most common deployment failures, but this manual procedure is available when you cannot or do not want to run the script.

The manual procedure creates only the app registration and its service principal. It does not create scanner managed identities (UAMIs). Later, when you deploy the outpost, Cortex XSIAM creates the scanner managed identities for you.

> **Note:** **Note:** To provide your own scanner managed identities, use the [shell script approach](the-shell-script-for-azure-app-registration.md) and add the `--add-uamis` flag instead of this manual procedure.

### Manual step 1: Before you begin

Confirm the prerequisites before you start. Skipping any of these causes the procedure to fail or causes a later `terraform apply` to fail.

* **Azure portal access:** A signed-in session for the Entra ID tenant where the app registration lives. This is usually your home tenant, not the monitored subscription's tenant.
* **Correct Entra ID tenant:** Before you open the portal, confirm which Entra ID tenant hosts the app registration. This is usually your home tenant, not the tenant that hosts the monitored subscription. If you sign in to the wrong tenant, you create the app registration in the wrong place, and the values you copy in [Step 3](#manual-step-3-copy-the-application-client-id-azure-portal) will not work with the Cortex XSIAM wizard.
* **Entra ID role:** Your account must hold the built-in `Application Developer` role on that tenant. By default any user can register applications, but if your tenant has disabled user registration, an administrator must grant you this role. Adding a service principal as an owner of the new app registration also requires the `Application Administrator` role on the tenant.
* **Terraform Runner Identity:** The service principal that runs `terraform apply` for this outpost must already exist in the same tenant. You add it as an owner of the new app registration in [Step 5](#manual-step-5-add-the-terraform-runner-as-an-owner-of-the-app-registration-azure-portal).

> **Note:** **Note**: Third-party interfaces are subject to change. The screenshots provided in this topic might differ slightly from your current software version.

### Manual step 2. Create the app registration (Azure portal)

The app registration is the Entra ID identity that Cortex uses to authenticate into your monitored Azure subscription. You create it from the Microsoft Entra ID blade in the Azure portal.

> **Note:** **Note:** Portal screens, field labels, and navigation paths reflect the cloud service provider's interface at the time of publication. Consult your cloud service provider's documentation for up-to-date instructions.

1. Sign in to the Azure portal at [https://portal.azure.com](https://portal.azure.com).
2. Navigate to **Microsoft Entra ID** > **App registrations**. Confirm that the tenant selector in the top-right of the portal shows the correct Entra ID tenant. Click **+ New registration**.
3. Configure the new registration with the following values:
   * **Name:** Choose a unique display name for the app registration, for example `cortex-cloud-outpost-primary`.
   * **Supported account types:** Select **Accounts in any organizational directory (Any Microsoft Entra ID directory - Multitenant)**. Multi-tenant is required because the app registration consents into the monitored tenant, which may be different from the home tenant. Choosing single-tenant here causes the Terraform plan to fail later with a `sign_in_audience must be 'AzureADMultipleOrgs'` error.
   * **Redirect URI:** Leave this field blank.
4. Click **Register**.

### Manual step 3: Copy the application (client) ID (Azure portal)

The application (client) ID is the value that Cortex uses to identify your app registration. You provide it to the Cortex XSIAM wizard and to the Terraform variables file in the next subtask.

On the **Overview** page of your new app registration, locate the **Application (client) ID** value. Copy it and save it in a temporary location. This value is your `customer_app_client_id`.

### Manual step 4: Copy the service principal object ID (Azure portal)

The service principal object ID is a separate identifier from the application (client) ID. Both are GUIDs, both are returned by the Azure portal, and they are not interchangeable. Cortex needs both values in the next subtask.

On the **Overview** page of your app registration, in the **Essentials** section, click the **Managed application in local directory** link. The portal navigates to the **Enterprise application** view for the same identity.

<figure><figcaption></figcaption></figure>

On the **Properties** page of the enterprise application, locate the **Object ID** value.

Copy it and save it next to the application (client) ID. This value is your `customer_sp_object_id`.

<figure><figcaption></figcaption></figure>

### Manual step 5: Add the Terraform runner as an owner of the app registration (Azure portal)

The Terraform runner needs to attach federated identity credentials to the app registration during `terraform apply`. Only owners of an app registration can attach federated identity credentials, so grant ownership now to avoid an HTTP 403 failure later.

Navigate back to **Microsoft Entra ID** > **App registrations**, and open your new app registration.

In the left navigation, select **Owners**, and then click **Add owners**.

In the search box, type the name or object ID of the Terraform Runner Identity. The service principal must be the same one that runs `terraform apply` for this outpost. Almost always this is a service principal, not a human user. If you select the wrong identity, the first federated identity credential creation fails at `terraform apply` time with an HTTP 403 / "Insufficient privileges" error.

Select the service principal in the search results, and click **Select**.

### Manual step 6: Record the values (editor)

In this step, you copy these IDs, which you will paste into the **Bring Your Own Scanner Managed Identities** fields of the outpost wizard when you create the outpost. Save the values to a temporary file until you create the outpost.

These IDs form the link between your new app registration (and UAMIs, if you created them) and the outpost.

| ID | Where to find this value | Where you use it next | Corresponding Terraform variable (for reference only) |
| --- | --- | --- | --- |
| Tenant | Available on the app registration **Overview** page as **Directory (tenant) ID**, or under **Microsoft Entra ID** > **Overview**. | The **Tenant ID** field in the outpost creation wizard. |  |
| App Client | The **Application (client) ID** field on the app registration **Overview** page. | The **Application (Client) ID** field in the outpost creation wizard | `customer_app_client_id` |
| Service Principal Object | The **Object ID** field on the enterprise application **Properties** page. | The **Service Principal Object ID** field in the outpost creation wizard | `customer_sp_object_id` |
| Agentless Disk Scanner | If you created scanner managed identities, navigate to **Managed Identities > \[**_**Your Agentless identity**_**] > Overview**. | The **Agentless Disk Scanner Resource ID** field in the outpost creation wizard | `customer_uami_agentless_id` |
| DSPM Scanner | If you created scanner managed identities, navigate to **Managed Identities > \[**_**Your DSPM identity**_**] > Overview**. | The **DSPM Scanner Resource ID** field in the outpost creation wizard | `customer_uami_dspm_id` |
| Registry Scanner | If you created scanner managed identities, navigate to **Managed Identities > \[**_**Your Registry identity**_**] > Overview**. | The **Registry Scanner Resource ID** field in the outpost creation wizard | `customer_uami_registry_id` |
| Serverless Scanner | If you created scanner managed identities, navigate to **Managed Identities > \[**_**Your Serverless identity**_**] > Overview**. | The **Serverless Scanner Resource ID** field in the outpost creation wizard | `customer_uami_serverless_id` |
| Egress Proxy | If you created scanner managed identities, navigate to **Managed Identities > \[**_**Your Egress Proxy identity**_**] > Overview**. | The **Egress Proxy Resource ID** field in the outpost creation wizard | `customer_uami_proxy_id` |

### What's next?

Your app registration is ready to use.

Next, create the outpost and enter the IDs in the wizard. For a custom outpost, see [Step 2. Configure global settings](../create-a-custom-outpost.md) in **Create a custom outpost**. For a standard outpost, see [Use your own app registration with a standard outpost](../../working-with-custom-outposts.md). Enter the values that you recorded in [Manual step 6](#manual-step-6-record-the-values-editor).
