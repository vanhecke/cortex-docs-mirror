# Create a custom outpost

Path: Cortex XSIAM Documentation > Configure Cortex XSIAM > Cortex XSIAM Data Sources and Connectors > Cloud service provider (CSP) onboarding > Outpost onboarding > Working with custom outposts > Create a custom outpost
Source: https://cortex-docs.paloaltonetworks.com/cortex-xsiam/configure-cortex-xsiam/cortex-xsiam-data-sources/cloud-service-provider-csp-onboarding/outpost-onboarding/working-with-custom-outposts/create-a-custom-outpost
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-runtime-security/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/outpost-onboarding/working-with-custom-outposts/create-a-custom-outpost
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-posture-management/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/outpost-onboarding/working-with-custom-outposts/create-a-custom-outpost
Source: https://cortex-docs.paloaltonetworks.com/cortex-xdr/configure-cortex-xdr/cortex-xdr-data-sources/cloud-service-provider-csp-onboarding/outpost-onboarding/working-with-custom-outposts/create-a-custom-outpost
Source: https://cortex-docs.paloaltonetworks.com/data-security-documentation/onboard-and-configure/csp-onboarding/outpost-onboarding/working-with-custom-outposts/create-a-custom-outpost
Applies to: Cortex XSIAM, Cortex Cloud, Cortex XDR, Cortex Data Security
Products: cortex-xsiam, data-ingestion, onboarding
Summary: Create a custom outpost with the Create Outpost wizard. Choose how the outpost reaches the internet, bring your own network (BYON) or app registration (BYOA) if you need to, and deploy the template in
Part: 2 of 3

## Step 1. Plan and prepare

Before you start the wizard, decide how the outpost reaches the internet, whether you bring your own network or app registration, and which deployment tool you use.

1. Review [Plan your custom outpost](plan-your-custom-outpost.md), and decide on the **Outpost networking** option.
2. If you plan to set **Outpost networking** to **Custom**, complete the [custom networking prerequisites](custom-networking-byon/custom-networking-prerequisites.md). Have the IDs of your network resources ready for each region.
3. (Azure) If you plan to bring your own app registration, complete the [prerequisites](bring-your-own-azure-app-registration-byoa/prerequisites-for-bringing-your-own-app-registration.md), and then [create the Azure app registration](bring-your-own-azure-app-registration-byoa/create-the-azure-app-registration.md). Have the IDs that you recorded ready.

> **Note:** **Notes:**
>
> **Note:** * Before you create your outpost, verify that your internet connection is active. An active internet connection is necessary for the notification to be sent to Cortex XSIAM to create the new outpost.
> * (Azure) Due to limitations in Terraform, the Azure subscription name cannot contain blanks.

## Step 2. Configure global settings

On the Global Settings page, you enter the outpost account and name, add cloud tags, choose how the outpost reaches the internet, and, for Azure, choose whether to bring your own app registration.

1. In Cortex XSIAM, navigate to **Settings > Data Sources and Integrations > Outposts**.
2. Click **New Outpost**, and then choose your CSP.
3.  Select **Custom Outpost**, and then click **Next**. The **Custom Outpost** wizard opens on the Global Settings page.

    > **Note:**
> **Note:** To see the resources that Cortex XSIAM creates for you in this outpost, click the information icon next to the wizard title. For the full lists, see [What Cortex creates in a custom outpost](custom-outpost-concepts/what-cortex-creates-in-a-custom-outpost.md).

4. Enter the account details according to your CSP.

**AWS**

* **Account ID:** The ID of the AWS account where Cortex XSIAM deploys the outpost.
* **Instance Name:** A name for the outpost. The instance name can be up to 255 characters.

**Azure**

1. (Optional) To use your own pre-created Entra ID app registration instead of having Cortex XSIAM create one automatically, toggle **Bring Your Own App Registration** on, and enter the following IDs. You recorded these IDs when you [created the Azure app registration](bring-your-own-azure-app-registration-byoa/create-the-azure-app-registration.md).
   * **Application (Client) ID:** The Application (Client) ID of your Azure app registration. This is the `customer_app_client_id` value that the helper shell script returns, or the value on the app registration's **Overview** page in the Azure portal.
   * **Service Principal Object ID:** The Object ID of the service principal associated with your Azure app registration. This is the `customer_sp_object_id` value that the helper shell script returns, or the **Object ID** on the enterprise application's **Properties** page. Do not confuse it with the Application (Client) ID. Both are UUIDs, and they are not interchangeable.
2. (Optional) If you turned on **Bring Your Own App Registration**, you can also supply your own pre-created managed identities instead of having Cortex XSIAM create them automatically. Toggle **Bring Your Own Scanner Managed Identities** on, and enter the Azure Resource Manager (ARM) resource ID of each of the following user-assigned managed identities (UAMIs). Enter all the identities. You need **Egress Proxy Resource ID** even if you set **Outpost networking** to **Egress routing off**. Each identity must be distinct and must be in the same subscription and tenant as the outpost. Keep the identities in a resource group that you own, outside the outpost resource group, so that they are not deleted if the outpost is removed.
   * **Agentless Disk Scanner Resource ID:** The identity that the agentless disk scanning (ADS) workload uses to snapshot and scan VM disks for vulnerabilities and malware. This is the `customer_uami_agentless_id` value that the helper shell script returns.
   * **DSPM Scanner Resource ID:** The identity that the DSPM scanner VM uses to scan data stores, such as Storage, SQL, and Cosmos DB, for sensitive data exposure. This is the `customer_uami_dspm_id` value.
   * **Registry Scanner Resource ID:** The identity that the registry scanner VM uses to pull and scan container images stored in Azure Container Registry. This is the `customer_uami_registry_id` value.
   * **Serverless Scanner Resource ID:** The identity that the serverless scanner VM uses to scan Azure Function Apps and other serverless code for vulnerabilities. This is the `customer_uami_serverless_id` value.
   * **Egress Proxy Resource ID:** The identity attached to the egress proxy VM. Scanner VMs route their outbound traffic, to Cortex XSIAM and to external services, through this proxy. This is the `customer_uami_proxy_id` value.
3. Enter the following details:
   * **Tenant ID:** The ID of the Microsoft Entra ID tenant in which you want to establish the outpost.
   * **Instance Name:** A name for the outpost. The instance name can be up to 255 characters.

**GCP**

* **Project ID:** The ID of the GCP project where Cortex XSIAM deploys the outpost.
* **Instance Name:** A name for the outpost. The instance name can be up to 255 characters.
* **Compute VPC ID:** This field appears only after you set **Outpost networking** to **Custom** in a later step. Enter the self-link of your VPC, for example `projects/my-project/global/networks/my-vpc`.

5. (Optional) Under **Cloud Tags**, click **Add Tag**, and enter a **Tag Key** and **Tag Value** for each tag to add to every new resource that Cortex XSIAM creates in the cloud environment. The `managed_by: paloaltonetworks` tag is defined by default and cannot be edited or removed. (GCP) GCP labels must use lowercase letters, numbers, or hyphens.
6. Under **Outpost networking**, choose how the outpost's scanner VMs reach the internet. For details about each option, see [Outpost networking options](custom-outpost-concepts/outpost-networking-options.md).
   * **Default:** Scanner VMs reach the internet through an egress proxy that Cortex XSIAM manages. No networking setup is required.
   * **Custom:** You bring your own network (BYON). In the next step, you provide the network for each region. You can also route the outpost's outbound traffic through your own proxy.
   *   **Egress routing off:** Scanner VMs have no outbound internet access. The wizard shows a warning that lists the Cortex XSIAM capabilities that do not work in this outpost.

       > **Warning:**
> **Important:** With **Egress routing off**, vulnerability feeds, public registry scanning, SaaS DSPM sources, and threat intelligence do not work in this outpost.

7. If you chose **Custom**, configure outbound access for the scanner VMs:
   * To use direct internet access through your own NAT gateway, leave **Outbound proxy** off. Ensure that your route tables and security groups allow outbound HTTPS (port 443) to `*.cortex.paloaltonetworks.com` and to cloud storage endpoints.
   * To route outbound traffic through your own forward proxy, toggle **Outbound proxy** on, and then configure the proxy.

**Configure the outbound proxy**

1. Enter the **Proxy address**, starting with `http://` or `https://`. You can use a hostname or an IP address. (AWS) You must use an IPv4 address. AWS does not support a hostname or an IPv6 address.
2. Enter the **Proxy port**, a number from 1 to 65535.
3.  (Optional) If your proxy requires a username and password, toggle **Requires authentication** on.

    &gt; **Note:**
&gt; **Note:** Cortex XSIAM does not store the proxy username and password. You provide them when you deploy the template. For Terraform, you pass them as the `proxy_username` and `proxy_password` variables. For CloudFormation, you enter them in the stack parameters.

4. (Optional) If your proxy performs TLS inspection, toggle **SSL/TLS inspection** on, and provide the **CA Certificate (Server)** that the scanner VMs must trust, in PEM format. Do one of the following:
   * Click **Paste PEM**, and paste the certificate content.
   * Click **Upload file**, and then drag and drop or browse to the PEM file.

8. Click **Next**.

## Step 3. Configure regional settings

On the Regional Settings page, you choose the regions the outpost operates in. What you enter depends on the **Outpost networking** option that you chose on the Global Settings page.

**Outpost networking: Default or Egress routing off**

Cortex XSIAM manages the network resources in each region that you select.

1. Under **Regions**, select one or more regions from the **Select Regions** list.
2. Click **Next**.

**Outpost networking: Custom**

You provide your own network in each region. Only the regions you add here are enabled for the outpost. You cannot mix regions that use your network with regions that use a network that Cortex XSIAM creates in the same outpost.

1. Click **Add Region**.
2. From the **Region** list, select the region.
3.  Enter the network details according to your CSP:

    * (AWS) **VPC ID**, and under **Subnets**, the **Zone Name** and **Subnet ID** of each subnet. To add a subnet in another Availability Zone, click **Add Subnet**. Each region must have at least one subnet.
    * (Azure) **Subnet Resource ID** and **Virtual Network ID**. The subnet must be in the virtual network that you enter.
    * (GCP) **Compute Subnetwork URI**, in the format `projects/<project>/regions/<region>/subnetworks/<subnetwork>`. The subnetwork must be in the VPC that you entered in **Compute VPC ID**.

    &gt; **Note:**
&gt; **Note:** To see the resources that Cortex XSIAM creates for you in this region, click the information icon on the region card.

4. Click **Save Changes**. Cortex XSIAM validates the region settings and saves the region.
5. To add another region, repeat the previous steps. To change a saved region, click **Edit**. To remove it, click **Delete**.
6. Click **Next**.

</subnetwork></region></project>

## Step 4. Review the summary and get the template

On the **Summary** page, you review your settings and choose how to deploy the template. Cortex XSIAM generates the outpost template.

1. Review the **Account Details**, **Outpost networking**, **Outbound proxy**, and **Cloud Tags** sections. To change a setting, click **Back**.
2.  Under **Outpost deployment**, choose how to deploy the template.

    > **Warning:**
> **Important:** (AWS) Choose your IaC tool carefully before you click an option. When you edit the outpost later, you can only download a template for the same IaC tool that you chose when you created it.

    * **Automated:** (AWS, Recommended) Click **Execute in AWS** to open the AWS CloudFormation console with the pre-populated template. Before you click, verify that you are logged in to the AWS account where you deploy the outpost.
    * **Generate Template:** Click **CloudFormation** (AWS) to download the CloudFormation template file, or click **Terraform** to download the Terraform template archive.
3. Click **Done**.

> **Note:** **Note:** If you leave the wizard before you deploy or download the template, the **Don't Forget** dialog appears. Click **Stay** to return to the wizard, or **Leave** to exit. The outpost does not appear on the **All Outposts** page until you deploy the template.

