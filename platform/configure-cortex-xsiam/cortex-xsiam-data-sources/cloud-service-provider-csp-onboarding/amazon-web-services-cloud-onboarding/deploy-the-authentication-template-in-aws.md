# Deploy the authentication template in AWS
> Learn how to deploy the Terraform or CloudFormation authentication template in Amazon Web Services.
Applies to: XSIAM XDR CLOUD-PM CLOUD-RT DSPM
Topics: data-ingestion, onboarding
src: cortex-xsiam/configure-cortex-xsiam/cortex-xsiam-data-sources/cloud-service-provider-csp-onboarding/amazon-web-services-cloud-onboarding/deploy-the-authentication-template-in-aws, cortex-xdr/configure-cortex-xdr/cortex-xdr-data-sources/cloud-service-provider-csp-onboarding/amazon-web-services-cloud-onboarding/deploy-the-authentication-template-in-aws, cortex-cloud-posture-management/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/amazon-web-services-cloud-onboarding/deploy-the-authentication-template-in-aws, cortex-cloud-runtime-security/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/amazon-web-services-cloud-onboarding/deploy-the-authentication-template-in-aws, data-security-documentation/onboard-and-configure/csp-onboarding/amazon-web-services-cloud-onboarding/deploy-the-authentication-template-in-aws

To connect your AWS account to Cortex, you must deploy an authentication template. The deployment method you use depends on the template type you downloaded from the AWS onboarding wizard.

**CloudFormation**
When you select to manually deploy the authentication template, you must connect to AWS Management Console to create a stack using the template file.

1. In AWS Management Console, navigate to [CloudFormation](https://console.aws.amazon.com/cloudformation/).
2. On the **Stacks** page, click **Create stack**, and then select **With new resources (standard)**.
3. On the **Create stack** page, in **Prerequisite - Prepare template**, select **Choose an existing template**.
4. In **Specify template**, select **Upload a template file**, then click **Choose file** and upload the template downloaded from Cortex. Click **Next**.
5. In the **Specify stack details** page, enter a **Stack name**.
6. In **Parameters**, review the values pre-populated by Cortex: **ExternalID**, **OutpostRoleArn**, and **CortexPlatformRoleName**. If you have enabled custom Control Tower audit log collection, the following pre-populated values are also displayed: **SqsQueueName** and **CloudTrailReadRoleName**. Do not change these values. The **ExternalID** is unique to your Cortex tenant and acts as a shared secret in the role's trust policy. Replacing it will prevent Cortex from assuming the role.
7. In **Parameters**, if you have enabled custom log collection, enter the following details:
   * `CloudTrailKmsArn`**:** (Optional) The ARN of the AWS KMS key used to encrypt the CloudTrail log files, if using.
   * `CloudTrailLogBucket`**:** The name of the Amazon S3 bucket where CloudTrail stores the log files.
   * `CloudTrailSnsArn`**:** The ARN of the Amazon SNS topic that CloudTrail uses to send notifications when new log files are delivered.
   * `LoggingAccountId`: (Only for custom Control Tower BYOB) The AWS Account ID of the dedicated AWS Control Tower logging account where the centralized S3 bucket resides.
   * `SnsTopicOuId`: (Only for custom Control Tower BYOB) OU containing the SNS topic account.
   * `LoggingAccountOuId`: (Only for custom Control Tower BYOB) OU containing the Log Archive account.
   * `OrganizationalUnitId`: (Only for organization or organizational unit scope) Organizational root ID.
8.  In **Parameters**, if you are onboarding an organization, you can optionally set the following parameters:

    * `DeploymentTargetOUs`: (Optional) A comma-separated list of organizational unit IDs that start with `ou-`, with no spaces after the commas. For example, `ou-abc1-11111111,ou-abc1-22222222`. Cortex deploys the member account resources only to accounts under the specified OUs. Accounts that you add to a target OU later receive the resources automatically. Leave the parameter empty to deploy to all accounts under the organization root. If you later remove an OU from the parameter, CloudFormation deletes the Cortex resources from the accounts in that OU. To deploy in stages, see Expand the deployment to more organizational units.
    * `MaxConcurrentPercentage`: (Optional) The maximum percentage of accounts that CloudFormation StackSets deploys to at the same time. Enter a value from 1 to 100. The default is 50. Increase the value to onboard a large organization faster.

    **Important:** If you set `DeploymentTargetOUs`, make sure the scope you selected in the onboarding wizard matches the target OUs. Accounts that are in the wizard scope but outside the target OUs show missing permissions, and the **Permissions** capability shows a **Warning** status. To align the scope, use **Modify Scope by OU/Account** in the onboarding wizard.

9. Click **Next** and **Next** again.
10. In **Review**, in the **Capabilities** section, acknowledge that CloudFormation might create IAM resources with custom names and click Submit. (This is required because the template creates the IAM roles Cortex uses to access your account.) The stack is complete when it appears in the Stacks list with status of **CREATE\_COMPLETE**.

When the template is successfully uploaded to AWS and the stack creation is complete, a Lambda function notifies Cortex and the cloud instance will appear as **Connected**. The initial discovery scan is then started. When the scan is complete, you can view the discovered assets in **Asset Inventory**.

#### Expand the deployment to more organizational units (optional)

If you onboarded an organization and set `DeploymentTargetOUs`, you can provision the member account resources in stages. Start with a few OUs, check that the resources are deployed, and then add more OUs. When you're ready, clear the parameter to deploy to all accounts under the organization root. You don't need to download a new template from Cortex.

1. In AWS Management Console, navigate to [CloudFormation](https://console.aws.amazon.com/cloudformation/).
2. On the **Stacks** page, select the stack that you created for the Cortex organization instance.
3. Select **Update stack → Make a direct update**.
4. On the **Update stack** page, select **Use existing template**, and then click **Next**.
5.  In **Parameters**, update `DeploymentTargetOUs`. Add the IDs of the OUs to deploy to, or clear the value to deploy to all accounts under the organization root. Don't change the other parameters.

    **Important:** If you remove an OU from `DeploymentTargetOUs`, CloudFormation deletes the Cortex resources from all accounts in that OU, and Cortex can no longer access those accounts.

[only XSIAM CLOUD-PM DSPM]

6. Click **Next** and **Next** again.
7. In **Review**, acknowledge that CloudFormation might create IAM resources with custom names, and then click **Submit**. The update is complete when the stack shows a status of **UPDATE\_COMPLETE**.
8. To check the deployment, on the **StackSets** page, open the `CortexPlatformRoleStackSetMember-<stack name>` StackSet, and then check that the stack instances for the accounts in the new OUs show a **CURRENT** status.
9. In Cortex, open the cloud instance, and then check that the **Permissions** capability doesn't show missing permissions.

[/only]

[only XDR CLOUD-RT]

6. Click **Next** and **Next** again.
7. In **Review**, acknowledge that CloudFormation might create IAM resources with custom names, and then click **Submit**. The update is complete when the stack shows a status of **UPDATE\_COMPLETE**.
8. To check the deployment, on the **StackSets** page, open the `CortexPlatformRoleStackSetMember-<stack name>` StackSet, and then check that the stack instances for the accounts in the new OUs show a **CURRENT** status.
9. In Cortex, open the cloud instance, and then check that the **Permissions** capability doesn't show missing permissions. For details, see Security capabilities.

[/only]

**Warning:**
**Important:** Make sure the scope you selected in the onboarding wizard matches the target OUs. To align the scope, edit the cloud instance and use **Modify Scope by OU/Account**. For details, see [Edit your onboarded CSP configuration](../edit-your-onboarded-csp-configuration.md).

**Terraform**
Downloading a Terraform template is only available for AWS account scope.

**Note:**
#### Prerequisites

Before you begin, ensure you have:

[only XSIAM XDR CLOUD-RT DSPM]

* Write permissions to your target AWS account.
* Installed Terraform on your local machine. You can download Terraform from the official [Terraform website](https://www.terraform.io/downloads.html) and follow the installation instructions for your operating system.
* Installed and configured the AWS CLI on your local machine with active credentials for your target AWS account.
* Reviewed the [introduction to Terraform for Cloud service provider (CSP) onboarding](../introduction-to-terraform-for-cloud-service-provider-csp-onboarding.md) to understand the underlying logic of how Terraform interacts with your cloud environment.

[/only]

[only CLOUD-PM]

* Write permissions to your target AWS account.
* Installed Terraform on your local machine. You can download Terraform from the official [Terraform website](https://www.terraform.io/downloads.html) and follow the installation instructions for your operating system.
* Installed and configured the [AWS CLI](https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html) on your local machine with active credentials for your target AWS account.
* Reviewed the [introduction to Terraform for Cloud service provider (CSP) onboarding](../introduction-to-terraform-for-cloud-service-provider-csp-onboarding.md) to understand the underlying logic of how Terraform interacts with your cloud environment.

[/only]

1. Open your local terminal (Command prompt, PowerShell, or Terminal).
2.  Log in to your AWS account using the AWS CLI:

    ```
    aws login
    ```
3. Create a directory on your local machine to store and run the Terraform code. If you have more than one AWS connector, you need a separate directory for each one:

```
mkdir -p ~/terraform/aws-connector-1

```

4. Navigate to the directory you created and extract the Terraform files. Ensure all necessary Terraform files are present (`main.tf`, `template_params.tfvars`, etc).

**Warning:**
You must not delete or move the Terraform files from this folder. It will prevent you from being able to [edit your cloud instance](../edit-your-onboarded-csp-configuration.md) in the future.

```
cd ~/terraform/aws-connector-1
tar -xzvf <your_template>.tar.gz
```

5. Initialize Terraform in your project directory:

```
terraform init
```

6. Apply your Terraform configuration using the downloaded parameter file. :

```
terraform apply --var-file=template_params.tfvars
```

7. If you selected custom audit log collection, Terraform prompts for:
   * `cloud_trail_logs_bucket`: The name of the Amazon S3 bucket where CloudTrail stores the log files.
   * `cloud_trail_sns_arn`: The ARN of the Amazon SNS topic that CloudTrail uses to send notifications when new log files are delivered.
   * `cloud_trail_kms_arn`: (Optional) The ARN of the AWS KMS key used to encrypt the CloudTrail log files, if using.

When the template is successfully deployed, a Lambda function notifies Cortex and the cloud instance will appear as **Connected**. The initial discovery scan is then started. When the scan is complete, you can view the discovered assets in **Asset Inventory**.
