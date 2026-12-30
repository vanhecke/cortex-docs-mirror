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
Part: 3 of 3

## Step 5. Execute the template in the CSP to deploy the outpost

In the previous step, you chose how to deploy the outpost template. Now, deploy the template in your CSP.

> **Note:** **Note:** This step includes instructions for third-party CSP consoles and tools, which the CSP might change. For the most up-to-date and accurate instructions, see your CSP's documentation.

**AWS: CloudFormation, automated (Execute in AWS)**

1. **Check prerequisites:** Before you begin, ensure you have:
   * A browser session that is logged in to the AWS Management Console with the AWS account where you deploy the outpost.
   * Permission to create a CloudFormation stack, StackSets, and their resources in the outpost account. The template creates IAM roles, customer-managed IAM policies, policy attachments, and instance profiles, each of which requires IAM administration permission. Grant one of the following:
     * The AdministratorAccess managed policy, or
     * The IAMFullAccess managed policy (or a custom policy granting the `iam:Role`, `iam:Policy`, and `iam:InstanceProfile` actions) together with permission to create the other required resources (CloudFormation, EC2, VPC, S3, SQS, KMS, and SSM Parameter Store).
2.  In the wizard, click **Execute in AWS**. The AWS CloudFormation console opens the **Quick create stack** page with the template and its parameters pre-populated.

    &gt; **Warning:**
&gt; **Important:** The link is valid for a limited time. Complete the following steps without delay.

3. Under **Provide a stack name**, enter a **Stack name**. The stack name can include letters (A-Z and a-z), numbers (0-9), and hyphens.
4. Review the stack parameters. Cortex XSIAM pre-populates the parameter values from the wizard. Do not change them, with the following exceptions:
   * (Optional) You can change the **Resource name prefix**.
   * If you turned on **Requires authentication** for the outbound proxy, enter the **Proxy username** and **Proxy password**. Cortex XSIAM does not store them.
   * If the `AWSServiceRoleForEC2Spot` or `AWSServiceRoleForRedshift` service-linked role already exists in the account, set **Create service-linked roles (set to false if they already exist)** to `false`.
5. Under **Capabilities**, select **I acknowledge that AWS CloudFormation might create IAM resources with custom names**, and click **Create stack**.
6. Return to Cortex XSIAM. The dialog shows the status **Connecting**. Click **Close**.
7. To check the progress of the deployment, in the AWS CloudFormation console, open the **Stacks** list. Wait until the stack status is **CREATE_COMPLETE**.

The template is deployed, and your outpost is created in **Connected** status. To view the outpost and its status, see [View and manage outposts](../view-and-manage-outposts.md).

**AWS: CloudFormation, manual (CloudFormation)**

1. **Check prerequisites:** Before you begin, ensure you have:
   * Access to the AWS Management Console for the AWS account where you deploy the outpost.
   * The same permissions as for the automated CloudFormation deployment.
   * A CloudFormation template file that you downloaded within the last 7 days. The template contains a registration link that expires 7 days after download. If the link expires, the outpost cannot register with Cortex XSIAM, and you need to download a new template.
2. In the AWS Management Console, open **CloudFormation** and click **Create stack &gt; With new resources (standard)**.
3. Select **Upload a template file**, choose the CloudFormation template file that you downloaded, and click **Next**.
4. Enter a stack name, and review the stack parameters. The downloaded template contains the parameter values from the wizard. Do not change them, with the following exceptions, and then click **Next**:
   * (Optional) You can change the **Resource name prefix**.
   * If you turned on **Requires authentication** for the outbound proxy, enter the **Proxy username** and **Proxy password**. Cortex XSIAM does not store them.
   * If the `AWSServiceRoleForEC2Spot` or `AWSServiceRoleForRedshift` service-linked role already exists in the account, set **Create service-linked roles (set to false if they already exist)** to `false`.
5. On the **Configure stack options** page, click **Next**.
6. Select **I acknowledge that AWS CloudFormation might create IAM resources with custom names**, and click **Submit**.
7. Wait until the stack status is **CREATE_COMPLETE**.

The template is deployed, and your outpost is created in **Connected** status. To view the outpost and its status, see [View and manage outposts](../view-and-manage-outposts.md).

<details>

<summary>AWS, Azure, and GCP: Terraform</summary>

1. **Check prerequisites:** Before you begin, ensure you have:
   * Installed Terraform on your local machine. You can download Terraform from the official [Terraform website](https://www.terraform.io/downloads.html) and follow the installation instructions for your operating system. (Azure) Use Terraform 1.9.4 or above.
   * Installed the CLI tool for your CSP: the AWS CLI (AWS), the Azure CLI (Azure), or the gcloud CLI (GCP).
   * A Terraform runner identity with the permissions to deploy the outpost. The permissions are the same as for a [standard outpost](../working-with-standard-outposts/create-a-standard-outpost.md). If you set **Outpost networking** to **Custom**, the runner also needs the network permissions listed in the [custom networking prerequisites](custom-networking-byon/custom-networking-prerequisites.md). If you bring your own app registration, the runner must be an owner of the app registration.
   * A Terraform template archive that you downloaded recently. The template contains a registration link that expires. If the link expires, download a new template from the wizard.
2. Open your local terminal (such as Command Prompt, PowerShell, or Terminal).
3. Log in to your CSP as the Terraform runner identity:
   *   (AWS) Log in with the profile that you configured with the `aws configure sso` wizard, and confirm the identity:

       ```
       aws sso login --profile <my-profile>
       aws sts get-caller-identity
       ```
   *   (Azure) Log in, select the outpost subscription, and confirm the identity. If the runner is a service principal, use `az login --service-principal`.

       ```
       az login
       az account set --subscription <subscription_id>
       az account show
       ```
   *   (GCP) Log in, and confirm the identity. For a service account, use application default credentials with `gcloud auth application-default login`.

       ```
       gcloud auth login
       gcloud auth list
       ```
4.  Create a directory on your local machine to store and run the Terraform code. If you are creating more than one outpost, you need a separate directory for each one:

    ```
    mkdir -p ~/terraform/custom-outpost-1
    ```
5.  Navigate to the directory you created and extract the Terraform files.

    ```
    cd ~/terraform/custom-outpost-1
    tar -xzvf <your_template>.tar.gz
    ```
6. (Optional) If you set **Outpost networking** to **Custom**, [validate your network and proxy values](custom-networking-byon/validate-your-network-and-proxy-values.md) in the `template_params.tfvars` file.
7.  Initialize Terraform in your project directory:

    ```
    terraform init
    ```
8.  Apply your Terraform configuration using the downloaded parameter file:

    ```
    terraform apply -var-file=template_params.tfvars
    ```

    If you turned on **Requires authentication** for the outbound proxy, pass the proxy credentials as variables:

    ```
    terraform apply -var-file=template_params.tfvars \
      -var="proxy_username=<user>" \
      -var="proxy_password=<password>"
    ```

    > **Warning:**
> **Important:** Do not add `proxy_username` or `proxy_password` to the `template_params.tfvars` file. The file is intended to be checked into source control, so anyone who reads the repository can read credentials in it. Cortex XSIAM moves the credentials into your CSP's secret store during the first apply: AWS SSM Parameter Store (AWS), Azure Key Vault (Azure), or GCP Secret Manager (GCP).

9. (Azure) When prompted for `var.input_ip_whitelist`, you can leave it empty to enable access from any public IP to the storage accounts. We recommend you to limit access to selected IPs. To limit access, enter a comma-separated list of public IP addresses, including your local machine's egress IP (to enable the completion of the Terraform run). For example: `8.8.8.8, 8.8.4.4`
10. Review the actions Terraform will perform and approve them by entering **yes**. If the plan fails, see the [Terraform validation reference](custom-networking-byon/terraform-validation-reference.md) and [Custom outpost troubleshooting](custom-outpost-troubleshooting.md).
11. Back up the Terraform state using one of the following methods, so that Terraform can upgrade or destroy the resources that it created for the outpost:
    * Create copies of the `terraform.tfstate` and `terraform.tfstate.backup` files. When you need to upgrade or destroy the outpost resources, move the copies to the working folder.
    * Use a backend block in your Terraform configuration to save the state. For more information, see [Backend block configuration overview](https://developer.hashicorp.com/terraform/language/backend).

The template is deployed, and your outpost is created in **Connected** status. To view the outpost and its status, see [View and manage outposts](../view-and-manage-outposts.md).

</details>

## Step 6. Verify the outpost

After the template deployment completes, verify that the outpost is created and that it connects to Cortex XSIAM.

* **Check Cortex XSIAM:** The outpost appears on the **All Outposts** page at **Settings > Data Sources and Integrations > Outposts**. The outpost status is **Connected** after the outpost registers with Cortex XSIAM.
* **(Azure) Check federated credentials:** In the Azure portal, go to your **App Registration > Certificates & secrets > Federated credentials**. The list shows federated identity credentials that Cortex XSIAM created. If you brought your own app registration, the credentials are on your app registration.
* **Check scanning:** Cortex XSIAM begins discovery and scanning after you onboard the CSP. The first scan can take some time to start. If no scan starts after a reasonable interval, see [Custom outpost troubleshooting](custom-outpost-troubleshooting.md).

## What's next?

Start (or continue) CSP onboarding. Run the onboarding wizard to generate an authentication template for [AWS](../../amazon-web-services-cloud-onboarding/onboard-amazon-web-services.md), [GCP](../../google-cloud-platform-cloud-onboarding/onboard-google-cloud-platform.md), or [Azure](../../microsoft-azure-cloud-onboarding/onboard-microsoft-azure.md).

If you set **Outpost networking** to **Custom**, review [Maintain your network after deployment](custom-networking-byon/maintain-your-network-after-deployment.md).
