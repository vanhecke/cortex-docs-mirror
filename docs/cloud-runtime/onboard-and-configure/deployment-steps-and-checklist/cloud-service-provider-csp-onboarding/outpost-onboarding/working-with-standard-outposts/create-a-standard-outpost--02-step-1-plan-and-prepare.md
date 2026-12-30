# Create a standard outpost

Path: Cortex Cloud Runtime Security > Onboard and Configure > Deployment steps and checklist > Cloud service provider (CSP) onboarding > Outpost onboarding > Working with standard outposts > Create a standard outpost
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-runtime-security/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/outpost-onboarding/working-with-standard-outposts/create-a-standard-outpost
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-posture-management/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/outpost-onboarding/working-with-standard-outposts/create-a-standard-outpost
Source: https://cortex-docs.paloaltonetworks.com/data-security-documentation/onboard-and-configure/csp-onboarding/outpost-onboarding/working-with-standard-outposts/create-a-standard-outpost
Applies to: Cortex Cloud, Cortex Data Security
Products: cortex-cloud-runtime, cortex-cloud
Summary: Instructions for creating a standard outpost while onboarding your CSP.
Part: 2 of 3

## Step 1. Plan and prepare

Review the [fundamentals and prerequisites](../outpost-fundamentals-and-planning.md) before starting.

> **Note:** **Notes:**
>
> **Note:** * Before you create your outpost, verify that your internet connection is active. An active internet connection is necessary for the notification to be sent to Cortex Cloud to create the new outpost.
> * (Azure) Due to limitations in Terraform, the Azure subscription name cannot contain blanks. Take this into account before onboarding.

## Step 2. Define the outpost with the outpost creation wizard

Start the outpost creation wizard:

1. In Cortex Cloud, navigate to **Settings → Data Sources & Integrations → Outposts**.
2. Click **New Outpost**.

> **Note:** **Tip**: Alternatively, while onboarding your Cortex Cloud with the cloud service provider (CSP) onboarding wizard, the wizard prompts you to choose a scan mode: **Cloud Scan** or **Scan With Outpost**. When choosing **Scan With Outpost**, you have the opportunity to create your outpost. To start the cloud service provider (CSP) onboarding wizard, navigate to **Settings → Data Sources & Integrations → Add New**.

Perform the steps according to your CSP.

**AWS**

1. Choose **AWS**.
2. If you are using a FedRAMP-certified (Government) Cortex Cloud tenant, you are able to choose between the following environments:
   * **Commercial:** (Default) Standard cloud deployment typically used for private and public sector organizations that do not require isolated government-specific infrastructure.
   * **Government:** AWS GovCloud environments for compatibility with FedRAMP-certified tenants.
3. Enter an **Instance Name** for the outpost. The instance name can be up to 255 characters.
4. (Optional) To limit the outpost to specific regions, toggle **Modify Scope by Regions** on, and then select one or more regions from the **Choose region** list. The outpost resources are deployed only in the selected regions, and only assets in those regions are scanned. When the toggle is off, all regions are included.
5. (Optional) Define tags and tag values to be added to any new resource created by Cortex Cloud in the cloud environment. The `managed_by: paloaltonetworks` tag is defined by default and cannot be edited or removed.
6. Click **Next**. Cortex Cloud generates the outpost template.
7.  Choose how to deploy the template.

    &gt; **Warning:**
&gt; **Important:** Choose your IaC tool carefully before you click an option. When you edit the outpost later, you can only download a template for the same IaC tool that you chose when you created it. For an outpost created with CloudFormation, either with **Execute in AWS** or **Download CloudFormation**, you can only download a CloudFormation template. For an outpost created with **Download Terraform**, you can only download a Terraform template.

    * **Automated:** (Recommended) Click **Execute in AWS** to open the AWS CloudFormation console with the pre-populated template. Before you click, verify that you are logged in to the AWS account that is dedicated to the outpost.
    * **Generate Template:** Click **Download CloudFormation** to download the CloudFormation template file, or click **Download Terraform** to download the Terraform template archive.
8. After you start the deployment or download the template, click **Close**.

**Azure**

When creating an outpost for a specific Azure subscription, the outpost account must be in the same Azure organization as the monitored subscriptions.

&gt; **Warning:** **Important:** If you want to deploy a Cortex Cloud Azure outpost using your own pre-created Entra ID app registration, follow the instructions for [Bring your own Azure app registration (BYOA)](../working-with-custom-outposts/bring-your-own-azure-app-registration-byoa.md). This type of outpost is designed for organizations with strict governance policies that require control over Entra ID tenant-level resources.

1. Choose **Azure.**
2. If you are using a FedRAMP-certified (Government) Cortex Cloud tenant, you are able to choose between the following environments:
   * **Commercial:** (Default) Standard cloud deployment typically used for private and public sector organizations that do not require isolated government-specific infrastructure.
   * **Government:** Microsoft Azure Government environments for compatibility with FedRAMP-certified tenants.
3.  Enter an **Instance Name** for the outpost, and the **Tenant ID** of the Azure tenant in which you want to establish the outpost. The tenant ID must be a valid Microsoft Entra ID tenant ID. If the format is not valid, the wizard shows **Invalid tenant ID format**.\\

    &gt; **Note:**
&gt; **Note:** Due to limitations in Terraform, the Azure subscription name cannot contain blanks.

4. (Optional) To limit the outpost to specific regions, toggle **Modify Scope by Regions** on, and then select one or more regions from the **Choose region** list. The outpost resources are deployed only in the selected regions, and only assets in those regions are scanned. When the toggle is off, all regions are included.
5. (Optional) Define tags and tag values to be added to any new resource created by Cortex Cloud in the cloud environment. The `managed_by: paloaltonetworks` tag is defined by default and cannot be edited or removed. The tags field is available only after you enter a valid tenant ID.
6. If you are deploying the outpost with your own pre-created Entra ID app registration, click **Show advanced settings**, and then configure the following settings. Before you begin, complete the [prerequisites](../working-with-custom-outposts/bring-your-own-azure-app-registration-byoa/prerequisites-for-bringing-your-own-app-registration.md) and [create the Azure app registration](../working-with-custom-outposts/bring-your-own-azure-app-registration-byoa/create-the-azure-app-registration.md).
   1. Toggle **Bring Your Own App Registration** on, and enter the following required IDs. Both values must be valid UUIDs.
      * **Application (Client) ID:** The Application (Client) ID of your Azure app registration. This is the `customer_app_client_id` value that the helper shell script returns, or the value on the app registration's **Overview** page in the Azure portal.
      * **Service Principal Object ID:** The Object ID of the service principal associated with your Azure app registration. This is the `customer_sp_object_id` value that the helper shell script returns, or the **Object ID** on the enterprise application's **Properties** page. Do not confuse it with the Application (Client) ID. Both are UUIDs, and they are not interchangeable.
   2. (Optional) To supply your own pre-created managed identities instead of having Cortex Cloud create them automatically, toggle **Bring Your Own Scanner Managed Identities** on, and enter the Azure Resource Manager (ARM) resource ID of each of the following user-assigned managed identities (UAMIs). All the fields are required when this toggle is on. Each identity must be distinct and must be in the same subscription and tenant as the outpost. Keep the identities in a resource group that you own, outside the outpost resource group, so that they are not deleted if the outpost is removed.
      * **Agentless Disk Scanner Resource ID:** The identity that the agentless disk scanning (ADS) workload uses to snapshot and scan VM disks for vulnerabilities and malware. Supplying your own identity lets you control exactly which disks Cortex Cloud can read for disk scanning. This is the `customer_uami_agentless_id` value that the helper shell script returns.
      * **DSPM Scanner Resource ID:** The identity that the DSPM scanner VM uses to scan data stores, such as Storage, SQL, and Cosmos DB, for sensitive data exposure. This is the identity that reads your data for classification, so supplying your own identity lets you limit and audit which data stores Cortex Cloud can access. This is the `customer_uami_dspm_id` value.
      * **Registry Scanner Resource ID:** The identity that the registry scanner VM uses to pull and scan container images stored in Azure Container Registry. Supplying your own identity lets you grant pull access only to the registries that you want Cortex Cloud to scan. This is the `customer_uami_registry_id` value.
      * **Serverless Scanner Resource ID:** The identity that the serverless scanner VM uses to scan Azure Function Apps and other serverless code for vulnerabilities. Supplying your own identity lets you control which function apps Cortex Cloud can read. This is the `customer_uami_serverless_id` value.
      * **Egress Proxy Resource ID:** The identity attached to the egress proxy VM. Scanner VMs route their outbound traffic, to Cortex Cloud and to external services, through this proxy. Supplying your own identity keeps the outpost's single outbound path under an identity that your organization governs. This is the `customer_uami_proxy_id` value.
7. Click **Next**. Cortex Cloud generates the outpost template.
8. Click **Download Terraform** to download the Terraform template file, and then click **Close**.

**GCP**

1. Choose **GCP**.
2. If you are using a FedRAMP-certified (Government) Cortex Cloud tenant, you are able to choose between the following environments:
   * **Commercial:** (Default) Standard cloud deployment typically used for private and public sector organizations that do not require isolated government-specific infrastructure.
   * **Government:** GCP Assured Workloads for compatibility with FedRAMP-certified tenants.
3. Enter an **Instance Name** for the outpost, and the **Project ID** of the GCP project.
4. (Optional) To limit the outpost to specific regions, toggle **Modify Scope by Regions** on, and then select one or more regions from the **Choose region** list. The outpost resources are deployed only in the selected regions, and only assets in those regions are scanned. When the toggle is off, all regions are included.
5. (Optional) Define tags and tag values to be added to any new resource created by Cortex Cloud in the cloud environment. The `managed_by: paloaltonetworks` label is defined by default and cannot be edited or removed. GCP labels must use lowercase letters. Each key and value can be up to 63 characters, and you can add up to 64 labels.
6. Click **Next**. Cortex Cloud generates the outpost template.
7. Click **Download Terraform** to download the Terraform template file, and then click **Close**.

