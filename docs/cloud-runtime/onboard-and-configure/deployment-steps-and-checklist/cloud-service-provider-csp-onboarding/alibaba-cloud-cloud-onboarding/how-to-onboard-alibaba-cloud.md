# How to onboard Alibaba Cloud

Path: Cortex Cloud Runtime Security > Onboard and Configure > Deployment steps and checklist > Cloud service provider (CSP) onboarding > Alibaba Cloud cloud onboarding > How to onboard Alibaba Cloud
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-runtime-security/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/alibaba-cloud-cloud-onboarding/how-to-onboard-alibaba-cloud
Products: cortex-cloud-runtime, cortex-cloud
Summary: Onboard Alibaba Cloud accounts to Cortex Cloud for cloud security monitoring and governance.
After completing the prerequisites, follow these instructions to onboard your Alibaba Cloud environment to Cortex Cloud.

### Access the Alibaba Cloud onboarding wizard in Cortex Cloud:

1. In Cortex Cloud, select **Settings → Data Sources & Integrations**.
2. On the **Data Sources & Integrations** page, click **+ Add New**.
3. On the **Add Data Sources or Integrations** page, search for **Alibaba Cloud**, then hover over it and click **Add**.

### Enter an instance name

* Enter a unique instance name or leave it empty to be automatically populated. The automatic naming convention is `ALIBABA-`\`\`. Cortex Cloud does not prevent you from reusing instance names, but it is best practice to use a unique name for every cloud instance.

### Configure advanced settings (optional)

* Click **Show advanced settings** to define the following advanced settings:
  *   **Environment Scanning:** Turns active scanning for this environment on or off. Environment scanning is available for all cloud service providers and all scope types. When you onboard an environment with environment scanning turned off, Cortex Cloud creates the cloud instance and you can deploy the template to grant permissions, but Cortex Cloud doesn't run permission checks, asset discovery, or security capability scans for the instance. The cloud instance shows a **Connected** status, and its security capabilities show a **Disabled** status. Use this option to grant permissions first and start scanning later, for example during a phased rollout.

      * **Modify Scope by Regions:** Use this setting to fine-tune your Alibaba Cloud scope, you can modify the scope by including or excluding specific regions.

      > **Warning:**
> **Important:** After you turn on environment scanning, either during onboarding or later by editing the cloud instance, you can't turn it off again.

  * **Cloud Tags:** Define tags and tag values to be added to any new resource created by Cortex Cloud in Alibaba Cloud. Note: The `managed_by = paloaltonetworks` tag is automatically added to all resources. This tag is mandatory. You cannot edit or remove this tag.
  * **Capability Provisioning:** Choose the optional security capabilities to provision. Adding a capability typically requires additional cloud provider permissions. For details, see [Alibaba security capabilities and deployment planning](alibaba-security-capabilities-and-deployment-planning.md).
    * **Agentless disk scanning:** (Recommended) Scans ECS instance disks for vulnerabilities, malware, and secrets without installing an agent.

### Save the configuration

1.  Click **Save**. Cortex Cloud generates a Terraform authentication template based on the settings you configured in the Alibaba Cloud onboarding wizard.

    If you turned off **Environment Scanning**, Cortex Cloud doesn't scan the cloud instance until you turn on scanning. For more information, see [Edit your onboarded CSP configuration](../edit-your-onboarded-csp-configuration.md).

> **Note:** Note: If the following error appears, contact support: "Validation failed: No valid managed outpost found for cloud provider ALIBABA_CLOUD".

2. Click **Download Terraform** to download the Terraform authentication template.

The Terraform authentication template is downloaded. To complete the process, deploy the Terraform authentication template in Alibaba Cloud.

### Deploy the authentication template

> **Note:** #### Prerequisites
>
> **Note:** Before you begin, ensure you have:
>
> **Note:** * Installed Terraform on your local machine. You can download Terraform from the official [Terraform website](https://www.terraform.io/downloads.html) and follow the installation instructions for your operating system.
> * Installed the [Alibaba Cloud CLI](https://www.alibabacloud.com/help/en/cli/installation-guide/) tool.

1. Log in to your Alibaba Cloud console and open [Cloud Shell](https://www.alibabacloud.com/products/cloud-shell).
2.  Create a directory on your local machine to store and run the Terraform code. If you have more than one Alibaba Cloud cloud instance, you need a separate directory for each one:

    ```
    mkdir -p ~/terraform/alibaba-cloud-connector-1
    ```
3.  Navigate to the directory you created and extract the Terraform files from the compressed archive you downloaded previously. Ensure all necessary Terraform files are present (main.tf, template_params.tfvars, and so on).

    #### Important

    Do not delete or move the Terraform files from this folder. It will prevent you from being able to [edit your cloud instance](../edit-your-onboarded-csp-configuration.md) in the future.

    ```
    cd ~/terraform/alibaba-cloud-connector-1
    tar -xzvf <your_template>.tar.gz.
    ```
4.  Initialize Terraform in your project directory:

    ```
    terraform init
    ```
5.  Apply your Terraform configuration using the downloaded parameter file:

    ```
    terraform apply --var-file=template_params.tfvars
    ```

    > **Note:**
> **Note:** If you enabled agentless disk scanning and the deployment fails with a KMS key quota error, run the deployment again with parallelism set to 1: `terraform apply -var-file=template_params.tfvars -parallelism=1`

6. When prompted, review the actions the Terraform will perform and approve them by entering yes.

The Terraform template is deployed. When the deployment completes, the template notifies Cortex Cloud, and Cortex Cloud connects the cloud instance automatically. If the cloud instance doesn't appear in **Cloud Instances**, for example because Cortex Cloud didn't receive the notification, [manually connect the pending cloud instance](../manually-connect-a-cloud-instance.md).
