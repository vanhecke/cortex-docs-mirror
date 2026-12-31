# Ingest network Route 53 logs from Amazon S3
> Collect network Route 53 logs from Amazon S3 in Cortex.
Applies to: XSIAM XDR CLOUD-RT
src: cortex-xsiam/configure-cortex-xsiam/cortex-xsiam-data-sources/vendor-specific-data-sources-and-connectors/amazon/amazon-s3/ingest-network-route-53-logs-from-amazon-s3, cortex-xdr/configure-cortex-xdr/cortex-xdr-data-sources/vendor-specific-data-sources/amazon/amazon-s3/ingest-network-route-53-logs-from-amazon-s3, cortex-cloud-runtime-security/cortex-cloud-data-sources-and-connectors/vendor-specific-data-sources/amazon/amazon-s3/ingest-network-route-53-logs-from-amazon-s3

[only XDR]

**Note:**
**License**

Requires the Data Collection add-on.

[/only]

You can forward network AWS Route 53 DNS logs to Cortex from Amazon Simple Storage Service (Amazon S3).

To receive network Route 53 DNS logs from Amazon S3, you must first configure data collection from Amazon S3. You can then configure the Collection Integrations settings in Cortex for Amazon S3. After you set up collection integration, Cortex begins receiving new logs and data from the source.

You can configure Amazon S3 with SQS notification using the AWS CloudFormation Script that we have created for you to make the process easier. The instructions below explain how to configure Cortex to receive network Route 53 DNS logs from Amazon S3 using SQS.

**Note:**
**Note**

For more information on configuring data collection from Amazon S3 for Route 53 DNS logs, see the [AWS Documentation](https://aws.amazon.com/blogs/aws/log-your-vpc-dns-queries-with-route-53-resolver-query-logs/).

When Cortex begins receiving logs, the app automatically creates an Amazon Route 53 Cortex Query Language (XQL) dataset (`amazon_route53_raw`). This enables you to search the logs with XQL Search using the dataset. For example, queries refer to the in-app XQL Library. For enhanced cloud protection, you can also configure Cortex to ingest network Route 53 DNS logs as Cortex network connection stories, which you can query with XQL Search using the `xdr_data` dataset with the preset called `network_story`. Cortex can also generate Cortex issues (Analytics, Correlation Rules, IOC, and BIOC) when relevant from Amazon Route 53 DNS logs. While Correlation Rules issues are generated on non-normalized and normalized logs, Analytics, IOC, and BIOC issues are only generated on normalized logs.

Enhanced cloud protection provides:

* Normalization of cloud logs
* Cloud logs stitching
* Enrichment with cloud data
* Detection based on cloud analytics
* Cloud-tailored investigations

Be sure you do the following tasks before you begin configuring data collection from Amazon S3 using the AWS CloudFormation Script.

[only XSIAM]

* Ensure that you have the proper permissions to run AWS CloudFormation with the script provided in Cortex XSIAM. You need at a minimum the following permissions in AWS for an Amazon S3 bucket and Amazon Simple Queue Service (SQS):
  * **Amazon S3 bucket**: `GetObject`
  * **SQS**: `ChangeMessageVisibility`, `ReceiveMessage`, `GetQueueAttributes`, and `DeleteMessage`.
* Ensure that you can access your Amazon Virtual Private Cloud (VPC) and have the necessary permissions to create Route 53 Resolver Query logs.
* Determine how you want to provide access to Cortex XSIAM to your logs and perform API operations. You have the following options.
  * Use Workload Federated Identity to allow the Cortex XSIAM log collector service account to assume an IAM role in your AWS account with a short-lived, Google-signed OIDC token instead of stored AWS access keys. This is the **Workload Federated Identity** option in the Amazon S3 collection configuration, which is selected by default when available. For setup instructions, see [Create a Workload Federated Identity role](create-a-workload-federated-identity-role.md).
  * Designate an AWS IAM user, where you will need to know the Account ID for the user and have the relevant permissions to create an access key/id for the relevant IAM user. This is the **Access Key** option in the Amazon S3 collection configuration.
  * Create an assumed role in AWS to delegate permissions to a Cortex XSIAM AWS service. This role grants Cortex XSIAM access to your logs. For more information, see [Creating a role to delegate permissions to an AWS service](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_create_for-service.html). This is the **STS AssumeRole** option in the Amazon S3 collection configuration. For more information on creating an assumed role for Cortex XSIAM, see [create an assumed role](create-an-assumed-role.md). To collect Amazon S3 logs that use server-side encryption (SSE), the user role must have an IAM policy that states that Cortex XSIAM has kms:Decrypt permissions. With this permission, Amazon S3 automatically detects if a bucket is encrypted and decrypts it. If you want to collect encrypted logs from different accounts, you must have the decrypt permissions for the user role also in the key policy for the master account Key Management Service (KMS). For more information, see [Allowing users in other accounts to use a KMS key](https://docs.aws.amazon.com/kms/latest/developerguide/key-policy-modifying-external-accounts.html).
* If you use **Workload Federated Identity**, ensure that you have IAM permissions to create identity providers, policies, and roles in your AWS account. Google (`accounts.google.com`) must be registered as an OIDC identity provider in your AWS account with `sts.amazonaws.com` as an audience. If it isn't registered yet, you register it when you create the role. You also need the Cortex XSIAM service account identifier, which you copy from the Amazon S3 collection configuration in Cortex XSIAM before you save the configuration. To collect logs that use server-side encryption with AWS KMS, add a statement that allows `kms:Decrypt` on the key ARN to the permissions policy of the IAM role.

[/only]

[only XDR CLOUD-RT]

* Ensure that you have the proper permissions to run AWS CloudFormation with the script provided in Cortex. You need at a minimum the following permissions in AWS for an Amazon S3 bucket and Amazon Simple Queue Service (SQS):
  * **Amazon S3 bucket**: `GetObject`
  * **SQS**: `ChangeMessageVisibility`, `ReceiveMessage`, `GetQueueAttributes`, and `DeleteMessage`.
* Ensure that you can access your Amazon Virtual Private Cloud (VPC) and have the necessary permissions to create Route 53 Resolver Query logs.
* Determine how you want to provide access to Cortex to your logs and perform API operations. You have the following options.
  * Use Workload Federated Identity to allow the Cortex log collector service account to assume an IAM role in your AWS account with a short-lived, Google-signed OIDC token instead of stored AWS access keys. This is the **Workload Federated Identity** option in the Amazon S3 collection configuration, which is selected by default when available. For setup instructions, see [Create a Workload Federated Identity role](create-a-workload-federated-identity-role.md).
  * Designate an AWS IAM user, where you will need to know the Account ID for the user and have the relevant permissions to create an access key/id for the relevant IAM user. This is the **Access Key** option in the Amazon S3 collection configuration.
  * Create an assumed role in AWS to delegate permissions to a Cortex AWS service. This role grants Cortex access to your logs. For more information, see [Creating a role to delegate permissions to an AWS service](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_create_for-service.html). This is the **STS AssumeRole** option in the Amazon S3 collection configuration. For more information on creating an assumed role for Cortex, see [Create an assumed role](create-an-assumed-role.md). To collect Amazon S3 logs that use server-side encryption (SSE), the user role must have an IAM policy that states that Cortex has kms:Decrypt permissions. With this permission, Amazon S3 automatically detects if a bucket is encrypted and decrypts it. If you want to collect encrypted logs from different accounts, you must have the decrypt permissions for the user role also in the key policy for the master account Key Management Service (KMS). For more information, see [Allowing users in other accounts to use a KMS key](https://docs.aws.amazon.com/kms/latest/developerguide/key-policy-modifying-external-accounts.html).
* If you use **Workload Federated Identity**, ensure that you have IAM permissions to create identity providers, policies, and roles in your AWS account. Google (`accounts.google.com`) must be registered as an OIDC identity provider in your AWS account with `sts.amazonaws.com` as an audience. If it isn't registered yet, you register it when you create the role. You also need the Cortex service account identifier, which you copy from the Amazon S3 collection configuration in Cortex before you save the configuration. To collect logs that use server-side encryption with AWS KMS, add a statement that allows `kms:Decrypt` on the key ARN to the permissions policy of the IAM role.

[/only]

Configure Cortex to receive network Route 53 DNS logs from Amazon S3 using the CloudFormation Script.

[only XSIAM]

1. Download the CloudFormation Script in Cortex XSIAM.
   1. Navigate to Settings → Data Sources & Integrations.
   2. On the Data Sources & Integrations page, click + Add New, search for Amazon S3, then hover over it and click Add.
   3. Select the authentication method to use for Cortex XSIAM to access your logs and perform API operations:
      * To use Workload Federated Identity, select **Workload Federated Identity**, which is selected by default when available. Ensure that you [create a Workload Federated Identity role](create-a-workload-federated-identity-role.md) before continuing.
      * To use a designated AWS IAM user with static credentials, select **Access Key**.
      * To use an IAM assumed role, select **STS AssumeRole**, and ensure that you [create an assumed role](create-an-assumed-role.md) for Cortex XSIAM before continuing with these instructions.
   4. For the Log Type, select Route 53 to configure your log collection to receive network Route 53 DNS logs from Amazon S3, and the following text is displayed under the field Download CloudFormation Script. See instructions here.
   5. Click the Download CloudFormation Script link to download the script to your computer.
2.  Create a new Stack in the CloudFormation Console with the script you downloaded from Cortex XSIAM.

[/only]

[only XDR CLOUD-RT]

1. Download the CloudFormation Script in Cortex.
   1. Navigate to Settings → Data Sources & Integrations.
   2. On the Data Sources & Integrations page, click + Add New, search for Amazon S3, then hover over it and click Add.
   3. Select the authentication method to use for Cortex to access your logs and perform API operations:
      * To use Workload Federated Identity, select **Workload Federated Identity**, which is selected by default when available. Ensure that you [create a Workload Federated Identity role](create-a-workload-federated-identity-role.md) before continuing.
      * To use a designated AWS IAM user with static credentials, select **Access Key**.
      * To use an IAM assumed role, select **STS AssumeRole**, and ensure that you [create an assumed role](create-an-assumed-role.md) for Cortex before continuing with these instructions.
   4. For the Log Type, select Route 53 to configure your log collection to receive network Route 53 DNS logs from Amazon S3, and the following text is displayed under the field Download CloudFormation Script. See instructions here.
   5. Click the Download CloudFormation Script. link to download the script to your computer.
2.  Create a new Stack in the CloudFormation Console with the script you downloaded from Cortex.

[/only]

    **Note**
For more information on creating a Stack, see [Creating a stack on the AWS CloudFormation console](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/cfn-console-create-stack.html).

    1. Log in to the [CloudFormation Console](https://console.aws.amazon.com/cloudformation/).
    2. From the CloudFormation → Stacks page, ensure that you have selected the correct region for your configuration.
    3. Select Create Slack → With new resources (standard).
    4. Specify the template that you want AWS CloudFormation to use to create your stack. This template is the script that you downloaded from Cortex, which will create an Amazon S3 bucket, Amazon Simple Queue Service (SQS) queue, and Queue Policy. Configure the following settings in the Specify template page.
       * Prerequisite - Prepare template → Prepare template: Select Template is ready.
       * Specify Template
         * Template source: Select Upload a template file.
         * Upload a template file: Choose file, and select the `CloudFormation-Script.json` file that you downloaded.
    5. Click Next.
    6. In the Specify stack details page, configure the following stack details.
       * Stack name: Specify a descriptive name for your stack.
       * Parameters → Cortex Flow Logs Integration
         * Bucket Name: Specify the name of the S3 bucket to create, where you can leave the default populated name as xdr-route53-logs or create a new one. The name must be unique.
         * Publisher Account ID: Specify the AWS IAM user account ID with whom you are sharing access.
         * Queue Name: Specify the name for your Amazon SQS queue to create, where you can leave the default populated name as xdr-route53 or create a new one. The name must be unique.
    7. Click Next.
    8. In the Configure stack options page, there is nothing to configure, so click Next.
    9.  In the Review page, look over the stack configuration settings that you have configured and if they are correct, click Create stack. If you need to make a change, click Edit beside the particular step that you want to update.

        The stack is created and is opened with the Events tab displayed. It can take a few minutes for the new Amazon S3 bucket, SQS queue, and Queue Policy to be created. Click Refresh to get updates. Once everything is created, leave the stack opened in the current browser as you will need to access information in the stack for other steps detailed below.

[only XSIAM]

        **Note**
For the Amazon S3 bucket created using CloudFormation, it is the customer’s responsibility to define a retention policy by creating a Lifecycle rule in the Management tab. We recommend setting the retention policy to at least 7 days to ensure the data can be retrieved under all circumstances.

[/only]

[only XDR CLOUD-RT]

        **Note**
For the Amazon S3 bucket created using CloudFormation, it is the customer’s responsibility to define a retention policy by creating a Lifecycle rule in the Management tab. We recommend setting the retention policy to at least 7 days to ensure that the data is retrieved under all circumstances.

[/only]

3. Configure Route 53 Query Logging in AWS.
   1. Log in to the [AWS Management Console](https://console.aws.amazon.com/).
   2. From the menu bar, ensure that you have selected the correct region for your configuration.
   3. Search for Route 53 and select Resolver → Query Logging.
   4. Configure query logging.
   5. Set the following parameters in the different sections on the Configure query logging page.
      * Query logging configuration name
        * Name: Specify a name for your Resolver query logging configuration.
      * Query logs destination
        * Destination for query logs: Select S3 bucket as the place where you want Resolver to publish query logs.
        * Amazon S3 bucket: Browse S3 to select the Amazon S3 bucket created after running the CloudFormation script, which is by default called xdr-route53-logs or select the one that you created.
      * VPCs to log queries for
        * Add VPC: Clicking the Add VPC button opens the Add VPC page, where you can choose the VPCs that you want to log queries for. When you are done, click Add.
   6. Click Configure query logging.
4.  Configure access keys for the AWS IAM user that Cortex uses for API operations.

    **Note**

- It is the responsibility of the customer’s organization to ensure that the user who performs this task of creating the access key is designated with the relevant permissions. Otherwise, this can cause the process to fail with errors.

- Skip this step if you are using an Assumed Role or Workload Federated Identity for Cortex.

[only XSIAM]

    1. Open the [AWS IAM Console](https://console.aws.amazon.com/iam/), and in the navigation pane, select Access management → Users.
    2. Select the User name of the AWS IAM user.
    3. Select the Security credentials tab, scroll down to the Access keys section, and click Create access key.
    4.  Click the copy icon next to the Access key ID and Secret access key, where you must click Show secret access key to see the secret key and record it somewhere safe before closing the window. You will need to provide these keys when you edit the Access policy of the SQS queue and when setting the AWS Client ID and AWS Client Secret in Cortex XSIAM. If you forget to record the keys and close the window, you will need to generate new keys and repeat this process.

[/only]

[only XDR CLOUD-RT]

    1. Open the [AWS IAM Console](https://console.aws.amazon.com/iam/), and in the navigation pane, select Access management → Users.
    2. Select the User name of the AWS IAM user.
    3. Select the Security credentials tab, scroll down to the Access keys section, and click Create access key.
    4.  Click the copy icon next to the Access key ID and Secret access key keys, where you must click Show secret access key to see the secret key and record them somewhere safe before closing the window. You will need to provide these keys when you edit the Access policy of the SQS queue and when setting the AWS Client ID and AWS Client Secret in Cortex. If you forget to record the keys and close the window, you will need to generate new keys and repeat this process.

[/only]

        **Note**
For more information, see [Managing access keys for IAM users](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_credentials_access-keys.html).

5.  When you create an Assumed Role, ensure that you edit the policy that defines the permissions for the role with the S3 Bucket ARN and SQS ARN, which is taken from the stack you created.

    **Note**
Skip this step if you are using an Access Key to provide access to Cortex. If you use Workload Federated Identity, use the S3 bucket ARN and SQS ARN from the stack in the permissions policy of the IAM role, as described in [Create a Workload Federated Identity role](create-a-workload-federated-identity-role.md).

[only XSIAM]

6. Configure the Amazon S3 collection in Cortex XSIAM.
   1. Navigate to Settings → Data Sources & Integrations.
   2. In the Amazon S3 configuration, click Add Instance to begin a new configuration.
   3. Set these parameters, where the parameters change depending on whether you configured Workload Federated Identity, an Access Key, or an STS AssumeRole.
      * SQS URL: Specify the SQS URL, which is taken from the stack you created. In the browser you left open after creating the stack, open the Outputs tab, copy the Value of the QueueURL and paste it in this field.
      * Name: Specify a descriptive name for your log collection configuration.
      * When setting Workload Federated Identity, set these parameters.
        * Role ARN: Specify the ARN of the IAM role that you created for Workload Federated Identity, in the format `arn:aws:iam::<ACCOUNT_ID>:role/<ROLE_NAME>`.
        * Audience: Enter `sts.amazonaws.com`. This value must match the `accounts.google.com:aud` condition in the IAM role trust policy.
        * Identifier: In the **Copy service account identifier** section, click **Identifier** to copy the Cortex XSIAM service account identifier for the `accounts.google.com:sub` condition in the IAM role trust policy.
      * When setting an Access Key, set these parameters.
        * AWS Client ID: Specify the Access key ID, which you received when you created access keys for the AWS IAM user in AWS.
        * AWS Client Secret: Specify the Secret access key you received when you created access keys for the AWS IAM user in AWS.
      * When setting an STS AssumeRole, set these parameters.
        * Role ARN: Specify the Role ARN for the assumed role you created for Cortex XSIAM in AWS.
        * External ID: Specify the External ID for the assumed role you created for Cortex XSIAM in AWS.
      *   Log Type: Select Route 53 to configure your log collection to receive network Route 53 DNS logs from Amazon S3. When configuring network Route 53 log collection, the following additional field is displayed for Enhanced Cloud Protection.

          You can Normalize DNS logs by selecting the checkbox (default configuration). When selected, Cortex XSIAM ingests the network Route 53 DNS logs as XDR network connection stories, which you can query using XQL Search from the `xdr_data` dataset using the preset called `network_story`.
   4.  Click **Test** to validate access, and then click **Enable**. For Workload Federated Identity, the **Test** button isn't available, so click **Enable**.

       When events start to come in, a green check mark appears underneath the Amazon S3 configuration with the number of logs received.

[/only]

[only XDR CLOUD-RT]

6. Configure the Amazon S3 collection in Cortex.
   1. Navigate to **Settings → Data Sources & Integrations**.
   2. On the **Data Sources & Integrations** page, click **+ Add New**, search for Amazon S3, then hover over it and click **Add**.
   3. Select the authentication method you configured and enter the following values:

**Workload Federated Identity**
Uses a short-lived OIDC token to assume an IAM role in your AWS account, without stored AWS access keys. Before you enter these values, set up the IAM role and its trust policy as described in [Create a Workload Federated Identity role](create-a-workload-federated-identity-role.md).

| Field | Input |
|---|---|
| SQS URL | Specify the **SQS URL**, which is the URL of the Amazon SQS that you configured in the AWS Management Console. |
| Name | Specify a descriptive name for your log collection configuration. |
| Role ARN | Specify the ARN of the IAM role that you created for Workload Federated Identity, in the format `arn:aws:iam::&#x3C;ACCOUNT_ID>:role/&#x3C;ROLE_NAME>`. You can copy it from the role **Summary** page. |
| Audience | Enter `sts.amazonaws.com`. This value must match the `accounts.google.com:aud` condition in the IAM role trust policy. |
| Log Type | Select **Route 53** to configure your log collection to receive network Route 53 DNS logs from Amazon S3. |
| Use DNS logs in analytics | If selected, Cortex ingests the network Route 53 DNS logs as Cortex network connection stories, which you can query using XQL Search from the `xdr_data` dataset using the preset called `network_story`. |

In the **Copy service account identifier** section, click **Identifier** to copy the Cortex service account identifier. Use this value in the `accounts.google.com:sub` condition of the IAM role trust policy. The identifier is available as soon as you select **Workload Federated Identity**, so you can copy it before you create the IAM role.

**Access Key**
Uses a designated AWS IAM user's static access key and secret to authenticate.

| Field | Input |
|---|---|
| SQS URL | Specify the **SQS URL**, which is the URL of the Amazon SQS that you configured in the AWS Management Console. |
| Name | Specify a descriptive name for your log collection configuration. |
| AWS Client ID | Specify the Access key ID, which you received when you configured access keys for the AWS IAM user in AWS. |
| AWS Client Secret | Specify the Secret access key you received when you configured access keys for the AWS IAM user in AWS. |
| Log Type | Select **Route 53** to configure your log collection to receive network Route 53 DNS logs from Amazon S3. |
| Use DNS logs in analytics | If selected, Cortex ingests the network Route 53 DNS logs as Cortex network connection stories, which you can query using XQL Search from the `xdr_data` dataset using the preset called `network_story`. |

**STS AssumeRole**
Delegates permissions to a Cortex AWS service using an IAM assumed role. For more information, see [Creating a role to delegate permissions to an AWS service](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_create_for-service.html).

| Field | Input |
|---|---|
| SQS URL | Specify the **SQS URL**, which is the URL of the Amazon SQS that you configured in the AWS Management Console. |
| Name | Specify a descriptive name for your log collection configuration. |
| Role ARN | Specify the Role ARN for the Assumed Role you created in AWS. |
| External ID | Specify the External ID for the Assumed Role you created in AWS. |
| Log Type | Select **Route 53** to configure your log collection to receive network Route 53 DNS logs from Amazon S3. |
| Use DNS logs in analytics | If selected, Cortex ingests the network Route 53 DNS logs as Cortex network connection stories, which you can query using XQL Search from the `xdr_data` dataset using the preset called `network_story`. |

4. Click **Test** to validate access, and then click **Enable**. For Workload Federated Identity, the **Test** button isn't available, so click **Enable**.

Once events start to come in, a green check mark appears underneath the Amazon S3 configuration with the number of logs received.

[/only]
