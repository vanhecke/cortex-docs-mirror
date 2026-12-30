# How to onboard Microsoft Azure with foundational configuration

Path: Cortex XSIAM Documentation > Configure Cortex XSIAM > Cortex XSIAM Data Sources and Connectors > Cloud service provider (CSP) onboarding > Microsoft Azure cloud onboarding > How to onboard Microsoft Azure with foundational configuration
Source: https://cortex-docs.paloaltonetworks.com/cortex-xsiam/configure-cortex-xsiam/cortex-xsiam-data-sources/cloud-service-provider-csp-onboarding/microsoft-azure-cloud-onboarding/how-to-onboard-microsoft-azure-with-foundational-configuration
> **Note:** **License type**
>
> **Note:** Onboarding Microsoft Azure using the foundational configuration is included with Cortex XSIAM NG SIEM, Cortex XSIAM Enterprise, and Cortex XSIAM Enterprise+ licenses. For more details on the CSP onboarding tiers and licensing, see [Understand CSP onboarding tiers and licensing](../understand-csp-onboarding-tiers-and-licensing.md).

This procedure describes foundational onboarding, which includes support of asset discovery and audit log collection. For the procedure describing comprehensive onboarding, see [How to onboard Microsoft Azure](how-to-onboard-microsoft-azure.md).

After completing the [prerequisites](prerequisites-for-onboarding-azure.md), follow these instructions to onboard your Microsoft Azure environment to Cortex XSIAM.

### Access the Azure onboarding wizard in Cortex XSIAM

1. In Cortex XSIAM, select **Settings → Data Sources & Integrations**.
2. On the **Data Sources & Integrations** page, click **+ Add New**.
3. On the **Add Data Sources or Integrations** page, search for Microsoft Azure, then hover over it and click **Add**.

### Select the environment (FedRAMP tenants only)

* If you use a FedRAMP-certified tenant, select the type of environment in the onboarding wizard:
  * **Government:** Microsoft Azure Government environments for compatibility with FedRAMP-certified tenants.
  * **Commercial:** (Default) Standard cloud deployment typically used for private and public sector organizations that do not require isolated government-specific infrastructure.

### Select the scope [](#select-the-scope)

* Select the scope for this cloud instance:
  * **Tenant:** (Default) A specific instance of Azure Active Directory, which can contain several subscriptions.
  * **Management Group:** A collection of Microsoft Azure subscriptions.
  * **Subscription:** A collection of Microsoft Azure resources associated with a specific Microsoft Azure tenant.

### Verify the service principal in your Azure tenant

Before Cortex XSIAM can proceed with onboarding, the Cortex XSIAM service principal must be present in your Azure tenant. Cortex XSIAM checks the status of the service principal automatically when you enter your tenant ID.

1.  Enter your Azure tenant ID in the **Tenant ID** field.

    Cortex XSIAM checks whether the Cortex XSIAM service principal already exists in your tenant and displays one of the following results:

    * **Service principal found** (green checkmark): The Cortex XSIAM service principal is already registered in your tenant. Click **Next** to continue with the onboarding wizard.
    * **Service principal not found**: The Cortex service principal does not yet exist in your tenant. Cortex XSIAM displays the Azure CLI command you must run to create it.
2.  If the Cortex service principal is not found, copy the Azure CLI command displayed in the wizard and run it in your terminal or in Azure Cloud Shell:

    ```
    az ad sp create --id <cortex-tenant-id>
    ```

    The user who runs this command must hold the **Application Administrator** Entra ID role.
3. After the command completes successfully, return to the Cortex XSIAM onboarding wizard and click **Verify** to verify that the Cortex service principal is now present in your tenant.

Cortex XSIAM performs a live verification of each tenant's approval status against Azure each time the list is displayed. If a previously approved tenant no longer shows a green checkmark, the Cortex XSIAM service principal may have been removed from the Azure tenant. Run the Azure CLI command again to re-create the service principal, then click **Validate**.

### Configure advanced settings (optional) [](#configure-advanced-settings-optional)

* Click **Show advanced settings** to define the following advanced settings:
  * **Instance Name:** Enter a unique instance name or leave it empty to be automatically populated. The automatic naming convention is `Azure-<tenantID>` or `Azure-<subscriptionID>`. Cortex XSIAM does not prevent you from reusing instance names, but it is best practice to use a unique name for every cloud instance.
  * **Scope Modifications:** Use these settings to fine-tune your Microsoft Azure scope. You can modify the scope by including or excluding specific regions. If you selected a Government environment, only Microsoft Azure Government regions are displayed. Additionally, if you selected a tenant or management group as the scope, you can modify the scope by including or excluding specific management groups or subscriptions. For more details, see [Apply region or account filters](../../../cortex-xsiam-data-sources.md). Scope modifications are not available when you are onboarding Microsoft Entra ID only.
  * **Additional Security Capabilities:** Choose which security capabilities you want to benefit from. Some security capabilities are enabled by default and can be modified. Adding security capability typically requires additional cloud provider permissions. For detailed information on the permissions required, see [Cloud service provider permissions](microsoft-azure-provider-permissions.md).
    * **Automation:** Use automation to pre-configure a list of integrations and associated commands to automate security issue responses. Commands can be utilized individually or as part of custom playbooks for issue remediation.
  * **Cloud Tags:** Define tags and tag values to be added to any new resource created by Cortex XSIAM in Microsoft Azure. Note: The `managed_by = paloaltonetworks` tag is automatically added to all resources. This tag is mandatory. You cannot edit or remove this tag.
* **Log Collection Configuration:** To maximize security coverage, include the collection of audit logs using Event Hub. Select the collection method:
  * **Automated collection:** Cortex XSIAM provisions the resource group, Event Hub namespace, Event Hub, consumer group, storage account, user-assigned managed identity (UAMI), federated identity credential, diagnostic settings, and role assignment resources in your Azure environment to collect audit logs.
    * **Tenant/management group scope:** A single diagnostic setting is created at the management group scope. Azure natively propagates Activity Logs from all child subscriptions through this management group-level setting and no per-subscription diagnostic setting is created. An Azure policy definition is also deployed to create the Cortex resource group in each child subscription.
    * **Cost considerations:** Event Hub pricing is based on throughput units and ingress/egress. High-volume environments with many subscriptions can generate significant event throughput. We recommend you review your [Azure Event Hubs pricing](https://azure.microsoft.com/en-us/pricing/details/event-hubs/) and expected event volume before enabling.
  *   **Custom** (user defined): Select this option to use an existing Event Hub for storing your audit logs.

      * When you deploy the authentication template in ARM, you will enter the following details: Event Hub name, Event Hub namespace, Event Hub resource group name.
      * Cortex XSIAM creates the user-assigned managed identity (UAMI), federated identity credential, role assignments, and consumer group.
      * After you deploy the stack in ARM, you must ensure that your existing Event Hub has the appropriate diagnostic settings configured to stream Azure Activity Logs.

      > **Warning:**
> It is critical to ensure that your namespace and Event Hub belong to the specific Azure subscription being onboarded. Cross-subscription or centralized logging is not currently supported.

### Save the configuration and download the template [](#save-the-configuration-and-download-the-template)

1. Click **Save**. Cortex XSIAM generates a Terraform or ARM authentication template based on the settings you configured in the Microsoft Azure onboarding wizard. Cortex XSIAM creates an instance in the pending state. For details on pending instances, see [Pending cloud instances](../pending-cloud-instances.md).
2.  Download the authentication template:

    * For onboarding Azure tenants and management groups, click one of the following:
      *   **Download Terraform** to download a Terraform file and proceed to [Finalize onboarding by applying the Terraform template's configuration](finalize-microsoft-azure-onboarding-by-executing-the-authentication-template.md).

          To onboard all subscriptions within a management group or tenant, our authentication template uses Azure Resource Management (ARM) templates internally. The ARM templates are encoded with base64 and located inside the `template_params.tfvars` file as the `policy_template` variable.
      * **Azure Resource Manager** to download a `tar.gz` file and proceed to [Finalize onboarding of tenants and management groups by deploying the Microsoft Azure Resource Manager (ARM) template](finalize-microsoft-azure-onboarding-by-executing-the-authentication-template.md).
    * For onboarding Azure subscriptions, click one of the following:
      * Download Terraform to download a Terraform file and proceed to [Finalize onboarding by applying the Terraform template's configuration](finalize-microsoft-azure-onboarding-by-executing-the-authentication-template.md).
      * Azure Resource Manager to download a JSON file and proceed to [Finalize onboarding of subscriptions by deploying the Microsoft Azure Resource Manager (ARM) template](https://cortex-docs.paloaltonetworks.com/cortex-xsiam/configure-cortex-xsiam/cortex-xsiam-data-sources/cloud-service-provider-csp-onboarding/microsoft-azure-cloud-onboarding/finalize-microsoft-azure-onboarding-by-executing-the-authentication-template#finalize-onboarding-of-subscriptions-by-deploying-the-microsoft-azure-resource-manager-arm-template).

    The authentication template is reusable and can be executed as many times as you want to create new cloud instances with the settings you defined in the Microsoft Azure onboarding wizard. The Terraform authentication template is valid for seven days from when it was created.
3. Click **Close**.
