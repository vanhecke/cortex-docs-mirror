# Create a standard outpost

Path: Cortex Cloud Runtime Security > Onboard and Configure > Deployment steps and checklist > Cloud service provider (CSP) onboarding > Outpost onboarding > Working with standard outposts > Create a standard outpost
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-runtime-security/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/outpost-onboarding/working-with-standard-outposts/create-a-standard-outpost
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-posture-management/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/outpost-onboarding/working-with-standard-outposts/create-a-standard-outpost
Source: https://cortex-docs.paloaltonetworks.com/data-security-documentation/onboard-and-configure/csp-onboarding/outpost-onboarding/working-with-standard-outposts/create-a-standard-outpost
Applies to: Cortex Cloud, Cortex Data Security
Products: cortex-cloud-runtime, cortex-cloud
Summary: Instructions for creating a standard outpost while onboarding your CSP.
Part: 3 of 3

## Step 3. **Execute the template in the CSP to deploy the outpost**

In the previous step, you chose how to deploy the outpost template in the outpost creation wizard.

Now, deploy the template in your CSP by performing the following.

> **Note:** **Note:** This step includes instructions for third-party CSP consoles and tools, which the CSP might change. For the most up-to-date and accurate instructions, see your CSP's documentation.

**AWS: CloudFormation, automated (Execute in AWS)**

1. **Check prerequisites:** Before you begin, ensure you have:
   * A browser session that is logged in to the AWS Management Console with the AWS account that is dedicated to the outpost.
   * Permission to create a CloudFormation stack, StackSets, and their resources in the outpost account. The template creates IAM roles, customer-managed IAM policies, policy attachments, and instance profiles, each of which requires IAM administration permission. Grant one of the following:
     * The AdministratorAccess managed policy, or
     * The IAMFullAccess managed policy (or a custom policy granting the `iam:Role`, `iam:Policy`, and `iam:InstanceProfile` actions) together with permission to create the other required resources (CloudFormation, EC2, VPC, S3, SQS, KMS, and SSM Parameter Store).
2.  In the outpost creation wizard, click **Execute in AWS**. The AWS CloudFormation console opens the **Quick create stack** page with the template and its parameters pre-populated.

    &gt; **Warning:**
&gt; **Important:** The link is valid for a limited time. Complete the following steps without delay.

3. Under **Provide a stack name**, enter a **Stack name**. The stack name can include letters (A-Z and a-z), numbers (0-9), and hyphens.
4. Review the stack parameters. Cortex Cloud pre-populates the parameter values from the outpost creation wizard. Do not change them, with the following exceptions:
   * (Optional) You can change the **Resource name prefix**.
   * If the `AWSServiceRoleForEC2Spot` or `AWSServiceRoleForRedshift` service-linked role already exists in the account, set **Create service-linked roles (set to false if they already exist)** to `false`.
5. Under **Capabilities**, select **I acknowledge that AWS CloudFormation might create IAM resources with custom names**, and click **Create stack**.
6. Return to Cortex Cloud. The **Create AWS Outpost** dialog shows the status **Connecting**. Click **Close**.
7. To check the progress of the deployment, in the AWS CloudFormation console, open the **Stacks** list. Wait until the stack status is **CREATE_COMPLETE**.

The template is deployed, and your outpost is created in **Connected** status. To view the outpost and its status, see [View and manage outposts](../view-and-manage-outposts.md).

**AWS: CloudFormation, manual (Download CloudFormation)**

1. **Check prerequisites:** Before you begin, ensure you have:
   * Access to the AWS Management Console for the AWS account that is dedicated to the outpost.
   * The same permissions as for the automated CloudFormation deployment.
   * A CloudFormation template file that you downloaded within the last 7 days. The template contains a registration link that expires 7 days after download. If the link expires, the outpost cannot register with Cortex Cloud, and you need to download a new template.
2. In the AWS Management Console, open **CloudFormation** and click **Create stack → With new resources (standard)**.
3. Select **Upload a template file**, choose the CloudFormation template file that you downloaded, and click **Next**.
4. Enter a stack name, and review the stack parameters. The downloaded template contains the parameter values from the outpost creation wizard. Do not change them, with the following exceptions, and then click **Next**:
   * (Optional) You can change the **Resource name prefix**.
   * If the `AWSServiceRoleForEC2Spot` or `AWSServiceRoleForRedshift` service-linked role already exists in the account, set **Create service-linked roles (set to false if they already exist)** to `false`.
5. On the **Configure stack options** page, click **Next**.
6. Select **I acknowledge that AWS CloudFormation might create IAM resources with custom names**, and click **Submit**.
7. Wait until the stack status is **CREATE_COMPLETE**.

The template is deployed, and your outpost is created in **Connected** status. To view the outpost and its status, see [View and manage outposts](../view-and-manage-outposts.md).

<details>

<summary>AWS: Terraform (Download Terraform)</summary>

1. **Check prerequisites:** Before you begin, ensure you have:
   * An AWS account.
   * Permission to create a stack and its resources in AWS on the designated outpost account. The onboarding script also creates IAM roles, customer-managed IAM policies, policy attachments, and instance profiles, which requires IAM administration permission. Grant one of the following:
     * The AdministratorAccess managed policy, or
     * The IAMFullAccess managed policy (or a custom policy granting the `iam:Role`, `iam:Policy`, and `iam:InstanceProfile` actions) together with permission to create the other required resources (EC2, VPC, S3, SQS, KMS, and SSM Parameter Store).
   * Installed Terraform on your local machine. You can download Terraform from the official [Terraform website](https://www.terraform.io/downloads.html) and follow the installation instructions for your operating system.
   * Installed the AWS CLI tool and configured your profile with the `aws configure sso` wizard.
2. Open your local terminal (such as Command Prompt, PowerShell, or Terminal).
3.  Log in to your AWS account using the AWS CLI:

    ```
    aws sso login --profile <my-profile>
    ```

    `<my-profile>` is the profile you configured with the `aws configure sso` wizard.
4.  Create a directory on your local machine to store and run the Terraform code. If you are creating more than one outpost, you need a separate directory for each one:

    ```
    mkdir -p ~/terraform/aws-outpost-1
    ```
5.  Navigate to the directory you created and extract the Terraform files.

    ```
    cd ~/terraform/aws-outpost-1
    tar -xzvf <your_template>.tar.gz
    ```
6.  Initialize Terraform in your project directory:

    ```
    terraform init
    ```
7.  Apply your Terraform configuration using the downloaded parameter file. When prompted, enter the subscription ID:

    ```
    terraform apply --var-file=template_params.tfvars
    ```
8. When prompted, review the actions Terraform will perform and approve them by entering **yes**.

The template is deployed, and your outpost is created in **Connected** status. To view the outpost and its status, see [View and manage outposts](../view-and-manage-outposts.md).

</details>

<details>

<summary>Azure</summary>

> **Note:** **Note:** If you deploy the outpost with your own pre-created Entra ID app registration, follow the same steps. The Terraform runner identity must be an owner of your app registration. For details, see [Bring your own Azure app registration (BYOA)](../working-with-custom-outposts/bring-your-own-azure-app-registration-byoa.md).

1. **Check prerequisites:** Before you begin, ensure you have:
   * An active Azure subscription.
   * Installed the Azure CLI tool.
   *   Permission to deploy a custom template and create its resources in Microsoft Azure on the designated outpost subscription scope. The onboarding script also creates custom role definitions and role assignments, which requires permission to manage access (Azure RBAC). Assign one of the following at the subscription scope:

       * The Owner role, or
       * The Contributor role together with the User Access Administrator role (for strict least-privilege, also add the Role Definition Administrator role).

       In Microsoft Entra ID, you also need the Cloud Application Administrator or Application Administrator privileged role.
   * Installed Terraform 1.9.4 or above on your local machine. You can download Terraform from the official [Terraform website](https://www.terraform.io/downloads.html) and follow the installation instructions for your operating system.
   * A static egress IP assigned to the machine running this Terraform. This is used to configure the Azure Storage IP whitelist (Recommended). Without this, future runs of this Terraform may fail on Azure storage configurations.
2. Open your local terminal (such as Command Prompt, PowerShell, or Terminal).
3.  Log in to your Azure account using the Azure CLI:

    ```
    az login
    ```
4.  If prompted, select the subscription_id of the designated subscription, or run:

    ```
    az account set --subscription <subscription_id>
    ```

    Where `<subscription_id>` is the subscription ID of the designated subscription.
5.  Create a directory on your local machine to store and run the Terraform code. If you are creating more than one outpost, you need a separate directory for each one:

    ```
    mkdir -p ~/terraform/azure-outpost-1
    ```
6.  Navigate to the directory you created and extract the Terraform files.

    ```
    cd ~/terraform/azure-outpost-1
    tar -xzvf <your_template>.tar.gz
    ```
7.  Initialize Terraform in your project directory:

    ```
    terraform init
    ```
8.  Apply your Terraform configuration using the downloaded parameter file. When prompted, enter the subscription ID:

    ```
    terraform apply --var-file=template_params.tfvars
    ```
9. When prompted for `var.input_ip_whitelist`, you can leave it empty to enable access from any public IP to the storage accounts. We recommend you to limit access to selected IPs. To limit access, enter a comma-separated list of public IP addresses, including your local machine's egress IP (to enable the completion of the Terraform run). For example: `8.8.8.8, 8.8.4.4`
10. Review the actions Terraform will perform and approve them by entering **yes**.
11. Back up the Terraform state using one of the following methods, so that Terraform can upgrade or destroy the resources that it created for the outpost:
    * Create copies of the `terraform.tfstate` and `terraform.tfstate.backup` files. When you need to upgrade or destroy the outpost resources, move the copies to the working folder.
    * Use a backend block in your Terraform configuration to save the state. For more information, see [Backend block configuration overview](https://developer.hashicorp.com/terraform/language/backend).

The template is deployed, and your outpost is created in **Connected** status. To view the outpost and its status, see [View and manage outposts](../view-and-manage-outposts.md).

</details>

<details>

<summary>GCP</summary>

1. **Check prerequisites:** Before you begin, ensure you have:
   * A GCP account.
   * Permission to create the required resources in your Google Cloud project. The onboarding script also creates custom IAM roles and project IAM policy bindings, which requires IAM administration permission. Grant one of the following at the project level:
     * The Owner (`roles/owner`) role, or
     * The Role Administrator (`roles/iam.roleAdmin`) and Project IAM Admin (`roles/resourcemanager.projectIamAdmin`) roles, together with the Editor (roles/editor) role (or the individual service admin roles for Compute, Storage, Pub/Sub, and Secret Manager).
   * Installed Terraform on your local machine. You can download Terraform from the official [Terraform website](https://www.terraform.io/downloads.html) and follow the installation instructions for your operating system.
   * Installed the GCP gcloud CLI tool.
2. Open your local terminal (such as Command Prompt, PowerShell, or Terminal).
3.  Log in to your GCP account using the gcloud CLI:

    ```
    gcloud auth login
    ```
4.  Create a directory on your local machine to store and run the Terraform code. If you are creating more than one outpost, you need a separate directory for each one:

    ```
    mkdir -p ~/terraform/gcp-outpost-1
    ```
5.  Navigate to the directory you created and extract the Terraform files.

    ```
    cd ~/terraform/gcp-outpost-1
    tar -xzvf <your_template>.tar.gz
    ```
6.  Initialize Terraform in your project directory:

    ```
    terraform init
    ```
7.  Apply your Terraform configuration using the downloaded parameter file. When prompted, enter the project ID:

    ```
    terraform apply --var-file=template_params.tfvars
    ```
8. When prompted, review the actions Terraform will perform and approve them by entering **yes**.

The template is deployed, and your outpost is created in **Connected** status. To view the outpost and its status, see [View and manage outposts](../view-and-manage-outposts.md).

</details>

## Step 4. Verify the outpost

After the template deployment completes:

* **(Azure) Check FICs**: In the Azure portal, go to your **App Registration → Certificates & secrets → Federated credentials**. You should see federated identity credentials created by Cortex Cloud.
* **Check Cortex Cloud**: The outpost appears in **Connected** status on the **All Outposts** page at **Settings → Data Sources & Integrations → Outposts**.

The necessary permissions are granted and a notification is sent to Cortex Cloud with the execution details.

## What's next?

Start (or continue) CSP onboarding. Run the onboarding wizard to generate an authentication template for [AWS](../../amazon-web-services-cloud-onboarding/onboard-amazon-web-services.md), [GCP](../../google-cloud-platform-cloud-onboarding/onboard-google-cloud-platform.md), or [Azure](../../microsoft-azure-cloud-onboarding/onboard-microsoft-azure.md).
