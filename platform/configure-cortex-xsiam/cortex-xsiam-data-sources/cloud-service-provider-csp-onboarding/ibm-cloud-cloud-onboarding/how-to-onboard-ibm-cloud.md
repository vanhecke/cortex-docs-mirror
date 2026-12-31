# How to onboard IBM Cloud
> Run the IBM Cloud onboarding wizard in Cortex to create a pending cloud instance and download the Terraform authentication template.
Applies to: XSIAM XDR CLOUD-PM CLOUD-RT
Topics: data-ingestion, onboarding
src: cortex-xsiam/configure-cortex-xsiam/cortex-xsiam-data-sources/cloud-service-provider-csp-onboarding/ibm-cloud-cloud-onboarding/how-to-onboard-ibm-cloud, cortex-xdr/configure-cortex-xdr/cortex-xdr-data-sources/cloud-service-provider-csp-onboarding/ibm-cloud-cloud-onboarding/how-to-onboard-ibm-cloud, cortex-cloud-posture-management/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/ibm-cloud-cloud-onboarding/how-to-onboard-ibm-cloud, cortex-cloud-runtime-security/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/ibm-cloud-cloud-onboarding/how-to-onboard-ibm-cloud

[only XSIAM]

**Note:**
#### License type

This feature is included with a Cortex XSIAM Premium license. It is also included with any other Cortex XSIAM license that has the Cloud Runtime Security or Cloud Posture Security add-ons.

[/only]

[only XDR]

[shared B0040]

[/only]

After you complete the prerequisites, run the IBM Cloud onboarding wizard in Cortex. The wizard creates a cloud instance in Pending status and generates the Terraform authentication template that you deploy in IBM Cloud.

## Open the IBM Cloud onboarding wizard

Open the wizard from the **Data Sources & Integrations** page.

1. In Cortex, select **Settings → Data Sources & Integrations**.
2. On the **Data Sources & Integrations** page, click **+ Add New**.
3. On the **Add Data Sources or Integrations** page, search for **IBM Cloud**, then hover over it and click **Add**.

## Review the scope and enter an instance name

The **Scope** field is set to **Account** and you can't change it. Each cloud instance represents one IBM Cloud account.

In **Instance Name**, enter a unique name for the cloud instance, or leave it empty to have Cortex populate it automatically. Cortex doesn't prevent you from reusing instance names, but it's best practice to use a unique name for every cloud instance.

## Configure advanced settings (optional)

Click **Show advanced settings** to define the following settings:

* **Scope Modifications:**
  * **Modify Scope by Regions:** Turn on to limit discovery to specific IBM Cloud regions. Select **Exclude** or **Include**, and then choose the regions. For the list of supported regions, see [IBM Cloud security capabilities and deployment planning](ibm-cloud-security-capabilities-and-deployment-planning.md).
  *   **Disable environment scanning:** Select to onboard the account with environment scanning turned off. Environment scanning is available for all cloud service providers and all scope types. When you onboard an account with environment scanning turned off, Cortex creates the cloud instance and you can deploy the template to grant permissions, but Cortex doesn't run permission checks, asset discovery, or security capability scans for the instance. The cloud instance shows a **Connected** status, and its security capabilities show a **Disabled** status. Use this option to grant permissions first and start scanning later, for example during a phased rollout.

      **Important:** After you turn on environment scanning, either during onboarding or later by editing the cloud instance, you can't turn it off again. When you clear **Disable environment scanning**, you can't select it again.

*   **Cloud Tags:** Define tags and tag values that Cortex attaches to the service ID it creates in your IBM Cloud account. IBM Cloud applies each tag as a `key:value` user tag.

    **Note:** The `managed_by:paloaltonetworks` tag is added automatically and is mandatory. You can't edit or remove it.

## Save the configuration and download the template

Save your settings to create the pending cloud instance and the Terraform authentication template.

1. Click **Save**. Cortex creates a cloud instance in Pending status and generates a Terraform authentication template based on your settings.
2. Click **Download Terraform** to download the Terraform authentication template, and then click **Close**.

The cloud instance stays in Pending status until you deploy the template and manually connect the instance. To continue, [deploy the Terraform authentication template in IBM Cloud](deploy-the-terraform-authentication-template-in-ibm-cloud.md).

**Note:**
**Note:** If you close the wizard without downloading the template, you can download it later. On the **Cloud Instances** page, remove the filter that hides pending instances, right-click the pending instance, and select **Re-download Connection Template**.
