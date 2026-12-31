# Configure data collection from Amazon S3 manually
> Collect data from Amazon S3 manually in Cortex.
Applies to: XSIAM XDR CLOUD-RT
src: cortex-xsiam/configure-cortex-xsiam/cortex-xsiam-data-sources/vendor-specific-data-sources-and-connectors/amazon/amazon-s3/configure-data-collection-from-amazon-s3-manually, cortex-xdr/configure-cortex-xdr/cortex-xdr-data-sources/vendor-specific-data-sources/amazon/amazon-s3/configure-data-collection-from-amazon-s3-manually, cortex-cloud-runtime-security/cortex-cloud-data-sources-and-connectors/vendor-specific-data-sources/amazon/amazon-s3/configure-data-collection-from-amazon-s3-manually

[only XDR]

**Note:**
**License**

Requires the Data Collection add-on.

[/only]

There are various reasons why you may need to configure data collection from Amazon S3 manually, as opposed to using the CloudFormation Script provided in Cortex. For example, if your organization does not use CloudFormation scripts, you will need to follow the instructions below, which explain at a high-level how to perform these steps manually with a link to the relevant topic in the Amazon S3 documentation with the detailed steps to follow.

As soon as Cortex begins receiving logs, the app automatically creates an Amazon S3 Cortex Query Language (XQL) dataset (`aws_s3_raw`). This enables you to search the logs with XQL Search using the dataset. For example queries, refer to the in-app XQL Library. For enhanced cloud protection, you can also configure Cortex to ingest network flow logs as Cortex network connection stories, which you can query with XQL Search using the `xdr_dataset` dataset with the preset called `network_story`. Cortex can also generate Cortex issues (Analytics, Correlations, IOC, and BIOC) when relevant from Amazon S3 logs. While Correlation Rules issues are generated on non-normalized and normalized logs, Analytics, IOC, and BIOC issues are only generated on normalized logs.

Enhanced cloud protection provides:

* Normalization of cloud logs
* Cloud logs stitching
* Enrichment with cloud data
* Detection based on cloud analytics
* Cloud-tailored investigations

Be sure you do the following tasks before you begin configuring data collection manually from Amazon CloudWatch to Amazon S3.

**Note:**
**Note:** If you already have an Amazon S3 bucket configured with VPC flow logs that you want to use for this configuration, you do not need to perform the prerequisite steps detailed in the first two bullets.

[only XSIAM]

* Ensure that you have at a minimum the following permissions in AWS for an Amazon S3 bucket and Amazon Simple Queue Service (SQS).
  * **Amazon S3 bucket**: `GetObject`
  * **SQS**: `ChangeMessageVisibility`, `ReceiveMessage`, `GetQueueAttributes`, and `DeleteMessage`.
*   Create a dedicated Amazon S3 bucket for collecting network flow logs with the default settings. For more information, see [Creating a bucket using the Amazon S3 Console](https://docs.aws.amazon.com/AmazonS3/latest/userguide/create-bucket-overview.html).

    It is your responsibility to define a retention policy for your Amazon S3 bucket by creating a Lifecycle rule in the Management tab. We recommend setting the retention policy to at least 7 days to ensure that the data can be retrieved under all circumstances.

* Ensure that you can access your Amazon Virtual Private Cloud (VPC) and have the necessary permissions to create flow logs.
* Determine how you want to provide access to Cortex XSIAM to your logs and perform API operations. You have the following options.
  * Use Workload Federated Identity to allow the Cortex XSIAM log collector service account to assume an IAM role in your AWS account with a short-lived, Google-signed OIDC token instead of stored AWS access keys. This is the **Workload Federated Identity** option in the Amazon S3 collection configuration, which is selected by default when available. For setup instructions, see [Create a Workload Federated Identity role](create-a-workload-federated-identity-role.md).
  * Designate an AWS IAM user, where you will need to know the Account ID for the user and have the relevant permissions to create an access key/id for the relevant IAM user. This is the **Access Key** option in the Amazon S3 collection configuration.
  * Create an assumed role in AWS to delegate permissions to a Cortex XSIAM AWS service. This role grants Cortex XSIAM access to your flow logs. For more information, see [Creating a role to delegate permissions to an AWS service](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_create_for-service.html). This is the **STS AssumeRole** option in the Amazon S3 collection configuration. For more information on creating an assumed role for Cortex XSIAM, see [Create an assumed role](create-an-assumed-role.md). To collect Amazon S3 logs that use server-side encryption (SSE), the user role must have an IAM policy that states that Cortex XSIAM has kms:Decrypt permissions. With this permission, Amazon S3 automatically detects if a bucket is encrypted and decrypts it. If you want to collect encrypted logs from different accounts, you must have the decrypt permissions for the user role also in the key policy for the master account Key Management Service (KMS). For more information, see [Allowing users in other accounts to use a KMS key](https://docs.aws.amazon.com/kms/latest/developerguide/key-policy-modifying-external-accounts.html).
* If you use **Workload Federated Identity**, ensure that you have IAM permissions to create identity providers, policies, and roles in your AWS account. Google (`accounts.google.com`) must be registered as an OIDC identity provider in your AWS account with `sts.amazonaws.com` as an audience. If it isn't registered yet, you register it when you create the role. You also need the Cortex XSIAM service account identifier, which you copy from the Amazon S3 collection configuration in Cortex XSIAM before you save the configuration. To collect logs that use server-side encryption with AWS KMS, add a statement that allows `kms:Decrypt` on the key ARN to the permissions policy of the IAM role.

[/only]

[only XDR CLOUD-RT]

* Ensure that you have at a minimum the following permissions in AWS for an Amazon S3 bucket and Amazon Simple Queue Service (SQS).
  * **Amazon S3 bucket**: `GetObject`
  * **SQS**: `ChangeMessageVisibility`, `ReceiveMessage`, `GetQueueAttributes`, and `DeleteMessage`.
* Create a dedicated Amazon S3 bucket for collecting network flow logs with the default settings. For more information, see [Creating a bucket using the Amazon S3 Console](https://docs.aws.amazon.com/AmazonS3/latest/userguide/create-bucket-overview.html). ### Note It is your responsibility to define a retention policy for your Amazon S3 bucket by creating a Lifecycle rule in the Management tab. We recommend setting the retention policy to at least 7 days to ensure that the data is retrieved under all circumstances.
* Ensure that you can access your Amazon Virtual Private Cloud (VPC) and have the necessary permissions to create flow logs.
* Determine how you want to provide access to Cortex to your logs and perform API operations. You have the following options.
  * Use Workload Federated Identity to allow the Cortex log collector service account to assume an IAM role in your AWS account with a short-lived, Google-signed OIDC token instead of stored AWS access keys. This is the **Workload Federated Identity** option in the Amazon S3 collection configuration, which is selected by default when available. For setup instructions, see [Create a Workload Federated Identity role](create-a-workload-federated-identity-role.md).
  * Designate an AWS IAM user, where you will need to know the Account ID for the user and have the relevant permissions to create an access key/id for the relevant IAM user. This is the **Access Key** option in the Amazon S3 collection configuration.
  * Create an assumed role in AWS to delegate permissions to a Cortex AWS service. This role grants Cortex access to your flow logs. For more information, see [Creating a role to delegate permissions to an AWS service](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_create_for-service.html). This is the **STS AssumeRole** option in the Amazon S3 collection configuration. For more information on creating an assumed role for Cortex, see [Create an assumed role](create-an-assumed-role.md). To collect Amazon S3 logs that use server-side encryption (SSE), the user role must have an IAM policy that states that Cortex has kms:Decrypt permissions. With this permission, Amazon S3 automatically detects if a bucket is encrypted and decrypts it. If you want to collect encrypted logs from different accounts, you must have the decrypt permissions for the user role also in the key policy for the master account Key Management Service (KMS). For more information, see [Allowing users in other accounts to use a KMS key](https://docs.aws.amazon.com/kms/latest/developerguide/key-policy-modifying-external-accounts.html).
* If you use **Workload Federated Identity**, ensure that you have IAM permissions to create identity providers, policies, and roles in your AWS account. Google (`accounts.google.com`) must be registered as an OIDC identity provider in your AWS account with `sts.amazonaws.com` as an audience. If it isn't registered yet, you register it when you create the role. You also need the Cortex service account identifier, which you copy from the Amazon S3 collection configuration in Cortex before you save the configuration. To collect logs that use server-side encryption with AWS KMS, add a statement that allows `kms:Decrypt` on the key ARN to the permissions policy of the IAM role.

[/only]

**Note:**
**Note:** For resources such as Amazon S3, SQS, VPC flow logs, and event notifications, you may use the default configurations; yet, these settings remain fully customizable to meet your specific environment requirements.

Configure Cortex to receive network flow logs from Amazon S3 manually.

1. Log in to the [AWS Management Console](https://console.aws.amazon.com/).
2. From the menu bar, ensure that you have selected the correct region for your configuration.
3.  Configure your Amazon Virtual Private Cloud (VPC) with flow logs. For more information, see [AWS VPC Flow Logs](https://docs.aws.amazon.com/vpc/latest/userguide/flow-logs.html).

    If you already have an Amazon S3 bucket configured with VPC flow logs, skip this step and go to Configure an Amazon Simple Queue Service (SQS).
4.  Configure an Amazon Simple Queue Service (SQS). For more information, see [Configuring Amazon SQS queues (console)](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-configuring.html).

    Ensure that you create your Amazon S3 bucket and Amazon SQS queue in the same region.
5. Configure an event notification to your Amazon SQS whenever a file is written to your Amazon S3 bucket. For more information, see [Amazon S3 Event Notifications](https://docs.aws.amazon.com/AmazonS3/latest/userguide/NotificationHowTo.html).
6. Configure access keys for the AWS IAM user that Cortex uses for API operations. For more information, see [Managing access keys for IAM users](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_credentials_access-keys.html).
   * It is the responsibility of the customer’s organization to ensure that the user who performs this task of creating the access key is designated with the relevant permissions. Otherwise, this can cause the process to fail with errors.
   * Skip this step if you are using an Assumed Role or Workload Federated Identity for Cortex.
7.  Update the Access Policy of your SQS queue and grant the required permissions mentioned above to the relevant IAM user. For more information, see [Granting permissions to publish event notification messages to a destination](https://docs.aws.amazon.com/AmazonS3/latest/userguide/grant-destinations-permissions-to-s3.html).

    Skip this step if you are using an Assumed Role or Workload Federated Identity for Cortex.
8. Configure the Amazon S3 collection in Cortex.
   1. Navigate to **Settings → Data Sources & Integrations**.
   2. On the **Data Sources & Integrations** page, click **+ Add New**, search for Amazon S3, then hover over it and click **Add**.
   3. Select the authentication method you configured and enter the following values:

**Workload Federated Identity**
Uses a short-lived OIDC token to assume an IAM role in your AWS account, without stored AWS access keys. Before you enter these values, set up the IAM role and its trust policy as described in [Create a Workload Federated Identity role](create-a-workload-federated-identity-role.md).

[only XSIAM]

| Field | Input |
|---|---|
| SQS URL | Specify the **SQS URL**, which is the URL of the Amazon SQS that you configured in the AWS Management Console. |
| Name | Specify a descriptive name for your log collection configuration. |
| Role ARN | Specify the ARN of the IAM role that you created for Workload Federated Identity, in the format `arn:aws:iam::<ACCOUNT_ID>:role/<ROLE_NAME>`. You can copy it from the role **Summary** page. |
| Audience | Enter `sts.amazonaws.com`. This value must match the `accounts.google.com:aud` condition in the IAM role trust policy. |
| Log Type | Select **Flow Logs** to configure your log collection to receive network flow logs from Amazon S3. |

[/only]

[only XDR CLOUD-RT]

| Field | Input |
|---|---|
| SQS URL | Specify the **SQS URL**, which is the URL of the Amazon SQS that you configured in the AWS Management Console. |
| Name | Specify a descriptive name for your log collection configuration. |
| Role ARN | Specify the ARN of the IAM role that you created for Workload Federated Identity, in the format `arn:aws:iam::&#x3C;ACCOUNT_ID>:role/&#x3C;ROLE_NAME>`. You can copy it from the role **Summary** page. |
| Audience | Enter `sts.amazonaws.com`. This value must match the `accounts.google.com:aud` condition in the IAM role trust policy. |
| Log Type | Select **Flow Logs** to configure your log collection to receive network flow logs from Amazon S3. |

[/only]

In the **Copy service account identifier** section, click **Identifier** to copy the Cortex service account identifier. Use this value in the `accounts.google.com:sub` condition of the IAM role trust policy. The identifier is available as soon as you select **Workload Federated Identity**, so you can copy it before you create the IAM role.

**Access Key**
Uses a designated AWS IAM user's static access key and secret to authenticate.

| Field | Input |
|---|---|
| SQS URL | Specify the **SQS URL**, which is the URL of the Amazon SQS that you configured in the AWS Management Console. |
| Name | Specify a descriptive name for your log collection configuration. |
| AWS Client ID | Specify the Access key ID, which you received when you configured access keys for the AWS IAM user in AWS. |
| AWS Client Secret | Specify the Secret access key you received when you configured access keys for the AWS IAM user in AWS. |
| Log Type | Select **Flow Logs** to configure your log collection to receive network flow logs from Amazon S3. |

**STS AssumeRole**
Delegates permissions to a Cortex AWS service using an IAM assumed role. For more information, see [Creating a role to delegate permissions to an AWS service](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_create_for-service.html).

| Field | Input |
|---|---|
| SQS URL | Specify the **SQS URL**, which is the URL of the Amazon SQS that you configured in the AWS Management Console. |
| Name | Specify a descriptive name for your log collection configuration. |
| Role ARN | Specify the Role ARN for the Assumed Role you created in AWS. |
| External ID | Specify the External ID for the Assumed Role you created in AWS. |
| Log Type | Select **Flow Logs** to configure your log collection to receive network flow logs from Amazon S3. |

[only XSIAM XDR]

9. Click **Test** to validate access, and then click **Enable**. For Workload Federated Identity, the **Test** button isn't available, so click **Enable**.

[/only]

[only CLOUD-RT]

4. Click **Test** to validate access, and then click **Enable**. For Workload Federated Identity, the **Test** button isn't available, so click **Enable**.

[/only]

Once events start to come in, a green check mark appears underneath the Amazon S3 configuration with the number of logs received.
