# Finalize Microsoft Azure onboarding by executing the authentication template
> Learn how to execute the authentication template file in Microsoft Azure for subscriptions, tenants, and management groups. We provide instructions both for applying the Terraform template's configura
Applies to: XSIAM XDR CLOUD-PM CLOUD-RT DSPM
Topics: data-ingestion, onboarding
src: cortex-xsiam/configure-cortex-xsiam/cortex-xsiam-data-sources/cloud-service-provider-csp-onboarding/microsoft-azure-cloud-onboarding/finalize-microsoft-azure-onboarding-by-executing-the-authentication-template, cortex-xdr/configure-cortex-xdr/cortex-xdr-data-sources/cloud-service-provider-csp-onboarding/microsoft-azure-cloud-onboarding/finalize-microsoft-azure-onboarding-by-executing-the-authentication-template, cortex-cloud-posture-management/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/microsoft-azure-cloud-onboarding/finalize-microsoft-azure-onboarding-by-executing-the-authentication-template, cortex-cloud-runtime-security/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/microsoft-azure-cloud-onboarding/finalize-microsoft-azure-onboarding-by-executing-the-authentication-template, data-security-documentation/onboard-and-configure/csp-onboarding/microsoft-azure-cloud-onboarding/finalize-microsoft-azure-onboarding-by-executing-the-authentication-template

While onboarding Microsoft Azure with the onboarding wizard, you have to choose one of the following options for executing an authentication template: Download Terraform or Azure Resource Manager.

After running the wizard, you finalize the onboarding by executing the template to provision the resources for subscriptions, management groups, and tenants in your cloud environment.

After the template is successfully executed, the initial discovery scan starts. When the scan completes, view your cloud assets in Asset Inventory.

**Finalize onboarding by applying the Terraform template's configuration**

If you selected the **Download Terraform** option in the Microsoft Azure onboarding wizard, execute the template with the CLI. You decide, based on your own use case, how you would like to perform the CLI commands, for example, locally or in CloudShell.

**Note:**
Prerequisites

Before you begin, ensure you have:

* An Azure subscription.
* A user with the required permissions for the relevant scope (subscription, management group, tenant). We recommend you create a dedicated role.
* Tenant ID and subscription ID. You can view these in Microsoft Azure Portal in **Management groups**.
* Installed Terraform on your local machine. You can download Terraform from the official [Terraform website](https://www.terraform.io/downloads.html) and follow the installation instructions for your operating system.
* Review the [Introduction to Terraform for Cloud service provider (CSP) onboarding](../introduction-to-terraform-for-cloud-service-provider-csp-onboarding.md) to get familiar with how Cortex works with Terraform for cloud onboarding.
* Installed the [Azure CLI tool](https://learn.microsoft.com/en-us/cli/azure/install-azure-cli?view=azure-cli-latest).

1. In your local terminal, log in to your Azure account using the Azure CLI:

`az login`

2. Create a directory on your local machine to store and run the Terraform code. If you have more than one Azure connector, you need a separate directory for each one:

`mkdir -p ~/terraform/azure-connector-1`

3. Navigate to the directory you created and extract the Terraform files. Ensure all necessary Terraform files are present (main.tf, template\_params.tfvars, and so on).

Do not delete or move the Terraform files from this folder. It will prevent you from being able to edit your cloud instance in the future.

```
cd ~/terraform/azure-connector-1
tar -xzvf <your_template>.tar.gz.
```

4. Initialize Terraform in your project directory:

`terraform init`

5. Apply your Terraform configuration using the downloaded parameter file:

`terraform apply --var-file=template_params.tfvars`

* When the CLI prompts you for a Group ID, enter the management group ID or the root tenant ID where you want to create Cortex resources.
* When the CLI prompts you for a Subscription ID, enter the subscription ID where you want to create Cortex resources. (This subscription is typically a subscription that the security team manages.)

6. When prompted, review the actions the Terraform will perform and approve them by entering yes.

The Terraform template is executed. If the Cortex service principal does not exist in your tenant, the template creates it before it deploys the remaining resources.

**Finalize onboarding of subscriptions by deploying the Microsoft Azure Resource Manager (ARM) template**

If you selected the **Azure Resource Manager** option in the Microsoft Azure onboarding wizard to onboard subscriptions, deploy the template with the CLI. You decide, based on your use case, how you would like to perform the CLI commands, for example, locally or in CloudShell.

**Note:**
Prerequisites

Before you begin, ensure you have:

* An Azure subscription.
* A user with the required permissions for the relevant scope (subscription, management group, tenant). We recommend you create a dedicated role.
* Tenant ID and subscription ID. You can view these in Microsoft Azure Portal in **Management groups**.
* Installed the [Azure CLI tool](https://learn.microsoft.com/en-us/cli/azure/install-azure-cli?view=azure-cli-latest).
* Authorization to create management group policies.

The file that you download at the end of the onboarding wizard is a `tar.gz` file that contains the ARM template (`template.json`), a parameters file, and the `onboard_subscription.sh` script. To deploy the template, extract the files and run the script.

1. In your local terminal or CloudShell, log in to your Azure account using the Azure CLI:

`az login --tenant <TENANT_ID>`

2. Create a directory, navigate to it, and extract the files. If you have more than one Azure connector, you need a separate directory for each one.

```
mkdir -p ~/azure-connector-1
cd ~/azure-connector-1
tar -xzvf <your_template>.tar.gz
```

3. Deploy the template: `bash onboard_subscription.sh`

When prompted, enter the following values:

* The tenant ID. It must match the tenant you are logged in to.
* The ID of the subscription you want to onboard.
* The Azure region where you want the onboarding resources to be created, such as `eastus` or `westus`. The default is `eastus`.

If you collect audit logs through an existing Event Hub, the script also prompts for the Event Hub namespace name, the Event Hub name, and the Event Hub resource group name.

If the Cortex service principal does not exist in your tenant, the script creates it before it deploys the remaining resources. The script then validates the deployment (`az deployment sub what-if`) and deploys the template to the subscription.

To verify the deployment was successful, check the Azure Portal under the "Deployments" section of the targeted subscription.

**Finalize onboarding of tenants and management groups by deploying the Microsoft Azure Resource Manager (ARM) template**

If you selected the Azure Resource Manager option in the Microsoft Azure onboarding wizard to onboard tenants or management groups, deploy the template with the CLI using Bash in CloudShell.

**Note:**
Prerequisites

Before you begin, ensure you have:

* An Azure subscription.
* A user with the required permissions for the relevant scope (subscription, management group, tenant). We recommend you create a dedicated role.
* Tenant ID and subscription ID. You can view these in Microsoft Azure Portal in **Management groups**.
* Installed the [Azure CLI tool](https://learn.microsoft.com/en-us/cli/azure/install-azure-cli?view=azure-cli-latest).
* Authorization to create management group policies.

1. To prepare for deployment, execute the following commands in a Bash-compliant terminal, such as the Bash environment in Azure Cloud Shell:
   1. | Step                                                                                                                                                  | Command                                                    |
|---|---|
| Create a folder on your local machine to store the `tar` file. If you have more than one Azure connector, you need a separate directory for each one. | `mkdir -p ~/azure-connector-1` |
| Navigate to the directory you created and extract the files. | `cd ~/azure-connector-1 tar -xzvf <your_template>.tar.gz.` |
2.  Deploy the template file: `bash onboard.sh`

    When prompted, enter the following values:

    * The Azure region where you want the resources to be created, such as `eastus` or `westus`.
    * The ID of the management group or tenant that you want to onboard.
    * The ID of the subscription where the deployment script will run.

    If the Cortex service principal does not exist in your tenant, the script creates it before it deploys the remaining resources.

    To verify the deployment was successful, check the Azure Portal under the **Deployments** section of the targeted management group, or tenant.
