# Ingest audit logs from AWS CloudTrail

Path: Cortex XSIAM Documentation > Configure Cortex XSIAM > Cortex XSIAM Data Sources and Connectors > Vendor-specific data sources and connectors > Amazon > Amazon S3 > Ingest audit logs from AWS CloudTrail
Source: https://cortex-docs.paloaltonetworks.com/cortex-xsiam/configure-cortex-xsiam/cortex-xsiam-data-sources/vendor-specific-data-sources-and-connectors/amazon/amazon-s3/ingest-audit-logs-from-aws-cloudtrail
Products: cortex-xsiam
Summary: Collect audit logs from AWS CloudTrail in Cortex XSIAM.
Part: 3 of 3
## Configure Cortex XSIAM to receive audit logs

To configure Cortex XSIAM to receive audit logs from Amazon S3 via AWS CloudTrail:

1. Log in to the [AWS Management Console](https://console.aws.amazon.com/).
2. From the menu bar, ensure that you have selected the correct region for your configuration.
3.  Configure an AWS CloudTrail trail with audit logs.

    > **Note:**
> - For more information on creating an AWS CloudTrail trail, see [Create a trail](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-create-a-trail-using-the-console-first-time.html).
> - If you already have an Amazon S3 bucket configured with AWS CloudTrail audit logs, skip this step and go to Configure an Amazon Simple Queue Service (SQS).

    1. Open the [CloudTrail Console](https://console.aws.amazon.com/cloudtrail/), and click Create trail.
    2.  Configure the following settings for your CloudTrail trail, where the default settings should be configured unless otherwise indicated.

        * Trail name: Specify a descriptive name for your CloudTrail trail.
        *   Storage location: Select Create new S3 bucket to configure a new Amazon S3 bucket, and specify a unique name in the Trail log bucket and folder field, or select Use existing S3 bucket and Browse to the S3 bucket you already created. If you select an existing Amazon S3 bucket, the bucket policy must grant CloudTrail permission to write to it. For information about manually editing the bucket policy, see [Amazon S3 Bucket Policy for CloudTrail](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/create-s3-bucket-policy-for-cloudtrail.html).

            > **Note:**
> It is your organization's responsibility to define a retention policy for your Amazon S3 bucket by creating a Lifecycle rule in the Management tab. We recommend setting the retention policy to at least 7 days to ensure that the data is retrieved under all circumstances.

        * Customer managed AWS KMS key: You can either select a New key and specify the AWS KMS alias, or select an Existing key, and select the AWS KMS alias. The KMS key and S3 bucket must be in the same region.
        * SNS notification delivery: (Optional) If you want to be notified whenever CloudTrail publishes a new log to your Amazon S3 bucket, click Enabled. Amazon Simple Notification Service (Amazon SNS) manages these notifications, which are sent for every log file delivery to your S3 bucket, as opposed to every event. When you enable this option, you can either Create a new SNS topic by selecting New and the SNS topic is displayed in the field, or use an Existing topic and select the SNS topic. For more information, see [Configure SNS Notifications for CloudTrail](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/configure-sns-notifications-for-cloudtrail.html).

        > **Note:**
> The CloudWatch Logs - optional settings are not supported and should be left disabled.

    3. Click **Next**, and configure the following Choose log events settings.
       * Event type: Leave the default Management events checkbox selected to capture audit logs. Depending on your system requirements, you can also select Data events to log the resource operations performed on or within a resource, or Insights events to identify unusual activity, errors, or user behavior in your account. Based on your selection, additional fields are displayed on the screen to configure under section headings with the same name as the event type.
       *   Management events section: Configure the following settings.

           -API activity: For Management events, select the API activities you want to log. By default, the Read and Write activities are logged.

           -Exclude AWS KMS events: (Optional) If you want to filter AWS Key Management Service (AWS KMS) events out of your trail, select the checkbox. By default, all AWS KMS events are included.
       * Data events section: (Optional) This section is displayed when you configure the Event type to include Data events, which relate to resource operations performed on or within a resource, such as reading and writing to a S3 bucket. For more information on configuring these optional settings in AWS CloudTrail, see [Creating a trail](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-create-a-trail-using-the-console-first-time.html).
       * Insights events section: (Optional) This section is displayed when you configure the Event type to include Insight events, which relate to unusual activities, errors, or user behavior on your account. For more information on configuring these optional settings in AWS CloudTrail, see [Creating a trail](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-create-a-trail-using-the-console-first-time.html).
    4. Click Next.
    5.  In the Review and create page, look over the trail configurations settings that you have configured and if they are correct, click Create trail. If you need to make a change, click Edit beside the particular step that you want to update.

        The new trail is listed in the Trails page, which lists the trails in your account from all Regions. It can take up to 15 minutes for CloudTrail to begin publishing log files. You can see the log files in the S3 bucket that you specified. For more information, see [Creating a trail](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-create-a-trail-using-the-console-first-time.html).
4.  Configure an Amazon Simple Queue Service (SQS).

    > **Note:**
> Ensure that you create your Amazon S3 bucket and Amazon SQS queue in the same region.

    1. In the [Amazon SQS Console](https://console.aws.amazon.com/sqs/), click Create Queue.
    2. Configure the following settings, where the default settings should be configured unless otherwise indicated.
       * Type: Select Standard queue (default).
       * Name: Specify a descriptive name for your SQS queue.
       * Configuration section: Leave the default settings for the various fields.
       *   Access policy → Choose method: Select Advanced and update the Access policy code in the editor window to enable your Amazon S3 bucket to publish event notification messages to your SQS queue. Use this sample code as a guide for defining the `"Statement"` with the following definitions:

           -**`"Resource"`**: Leave the automatically generated ARN for the SQS queue that is set in the code, which uses the format `"arn:sqs:region:account-id:queue-name"`.

           You can retrieve your bucket’s ARN by opening the [Amazon S3 Console](https://console.aws.amazon.com/s3/) in a browser window. In the Buckets section, select the bucket that you created for collecting the AWS CloudTrail logs, click Copy ARN, and paste the ARN in the field.

           <figure><figcaption></figcaption></figure>

           > **Note:**
> For more information on granting permissions to publish messages to an SQS queue, see [Granting permissions to publish event notification messages to a destination](https://docs.aws.amazon.com/AmazonS3/latest/userguide/grant-destinations-permissions-to-s3.html).

           ```
{
             "Version": "2012-10-17",
             "Statement": [
               {
                 "Effect": "Allow",
                 "Principal": {
                   "Service": "s3.amazonaws.com"
                 },
                 "Action": "SQS:SendMessage",
                 "Resource": "[Leave automatically generated ARN for the SQS queue defined by AWS]",
                 "Condition": {
                   "ArnLike": {
                     "aws:SourceArn": "[ARN of your Amazon S3 bucket]"
                   }
                 }
               }
             ]
           }
           
```
       * Dead-letter queue section: We recommend that you configure a queue for sending undeliverable messages by selecting Enabled, and then in the Choose queue field selecting the queue to send the messages. You may need to create a new queue for this, if you do not already have one set up. For more information, see [Amazon SQS dead-letter queues](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-dead-letter-queues.html).
    3.  Click Create queue.

        Once the SQS is created, a message indicating that the queue was successfully configured is displayed at the top of the page.
5. Configure an event notification to your Amazon SQS whenever a file is written to your Amazon S3 bucket.
   1. Open the [Amazon S3 Console](https://console.aws.amazon.com/s3/) and in the Properties tab of your Amazon S3 bucket, scroll down to the Event notifications section, and click Create event notification.
   2. Configure the following settings.
      * Event name: Specify a descriptive name for your event notification containing up to 255 characters.
      * Prefix: Do not set a prefix as the Amazon S3 bucket is meant to be a dedicated bucket for collecting audit logs.
      * Event types: Select All object create events for the type of event notifications that you want to receive.
      * Destination: Select SQS queue to send notifications to an SQS queue to be read by a server.
      *   Specify SQS queue: You can either select Choose from your SQS queues and then select the SQS queue, or select Enter SQS queue ARN and specify the ARN in the SQS queue field.

          You can retrieve your SQS queue ARN by opening another instance of the AWS Management Console in a browser window, and opening the [Amazon SQS Console](https://console.aws.amazon.com/sqs/), and selecting the Amazon SQS that you created. In the Details section, under ARN, click the copy icon ([image: copy-icon.png]), and paste the ARN in the field.

          [image: sqs-arn2.png]
   3.  Click **Save changes**.

       Once the event notification is created, a message indicating that the event notification was successfully created is displayed at the top of the page.

       > **Note:**
> If you receive an error when trying to save your changes, you should ensure that the permissions are set up correctly.

6.  Configure access keys for the AWS IAM user that Cortex XSIAM uses for API operations.

    > **Note:**
> - It your organization's responsibility to ensure that the user who performs this task of creating the access key is designated with the relevant permissions. Otherwise, this can cause the process to fail with errors.
> - Skip this step if you are using an **Assumed Role** or **Workload Federated Identity** for Cortex XSIAM.

    1. Open the [AWS IAM Console](https://console.aws.amazon.com/iam/), and in the navigation pane, select Access management → Users.
    2. Select the User name of the AWS IAM user.
    3. Select the Security credentials tab, scroll down to the Access keys section, and click Create access key.
    4.  Click the copy icon next to the Access key ID and Secret access key keys, where you must click Show secret access key to see the secret key and record them somewhere safe before closing the window. You will need to provide these keys when you edit the Access policy of the SQS queue and when setting the AWS Client ID and AWS Client Secret in Cortex XSIAM. If you forget to record the keys and close the window, you will need to generate new keys and repeat this process.

        > **Note:**
> For more information, see [Managing access keys for IAM users](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_credentials_access-keys.html).

7.  Update the Access policy of your Amazon SQS queue.

    Skip this step if you are using an **Assumed Role** or **Workload Federated Identity** for Cortex XSIAM.

    1. In the [Amazon SQS Console](https://console.aws.amazon.com/sqs/), select the SQS queue that you created in Configure an Amazon Simple Queue Service (SQS).
    2. Select the Access policy tab, and Edit the Access policy code in the editor window to enable the IAM user to perform operations on the Amazon SQS with permissions to `SQS:ChangeMessageVisibility`, `SQS:DeleteMessage`, `SQS:ReceiveMessage`, and `SQS:GetQueueAttributes`. Use this sample code as a guide for defining the `"Sid": "__receiver_statement"` with the following definitions:
       * **`"aws:SourceArn"`**: Specify the ARN of the AWS IAM user. You can retrieve the User ARN from the Security credentials tab, which you accessed when configuring access keys for the AWS API user.
       *   **`"Resource"`**: Leave the automatically generated ARN for the SQS queue that is set in the code, which uses the format `"arn:sqs:region:account-id:queue-name"`.

           > **Note:**
> For more information on granting permissions to publish messages to an SQS queue, see [Granting permissions to publish event notification messages to a destination](https://docs.aws.amazon.com/AmazonS3/latest/userguide/grant-destinations-permissions-to-s3.html).

           ```
{
             "Version": "2012-10-17",
             "Statement": [
               {
                 "Effect": "Allow",
                 "Principal": {
                   "Service": "s3.amazonaws.com"
                 },
                 "Action": "SQS:SendMessage",
                 "Resource": "[Leave automatically generated ARN for the SQS queue defined by AWS]",
                 "Condition": {
                   "ArnLike": {
                     "aws:SourceArn": "[ARN of your Amazon S3 bucket]"
                   }
                 }
               },
               {
                 "Sid": "__receiver_statement",
                 "Effect": "Allow",
                 "Principal": {
                   "AWS": "[Add the ARN for the AWS IAM user]"
                 },
                 "Action": [
                   "SQS:ChangeMessageVisibility",
                   "SQS:DeleteMessage",
                   "SQS:ReceiveMessage",
                   "sqs:GetQueueAttributes"
                 ],
                 "Resource": "[Leave automatically generated ARN for the SQS queue defined by AWS]"
               }
             ]
           }
           
```
8. Configure the Amazon S3 collection in Cortex XSIAM.
   1. Navigate to Settings → Data Sources & Integrations.
   2. On the Data Sources & Integrations page, click + Add New, search for Amazon S3, then hover over it and click Add.
   3. Set these parameters, where the parameters change depending on whether you configured Workload Federated Identity, an Access Key, or an STS AssumeRole.
      * Select the authentication method. **Workload Federated Identity** is selected by default when available; before you continue, [create a Workload Federated Identity role](create-a-workload-federated-identity-role.md). To use a designated AWS IAM user, select **Access Key**. To use an assumed role, select **STS AssumeRole**, and ensure that you [create an assumed role](create-an-assumed-role.md) for Cortex XSIAM before continuing with these instructions. In addition, when you create an assumed role for Cortex XSIAM, ensure that you edit the policy that defines the permissions for the role with the Amazon S3 Bucket ARN and SQS ARN.
      * SQS URL: Specify the SQS URL, which is the URL of the Amazon SQS that you configured in the AWS Management Console.
      * Name: Specify a descriptive name for your log collection configuration.
      * When setting Workload Federated Identity, set these parameters.
        * Role ARN: Specify the ARN of the IAM role that you created for Workload Federated Identity, in the format `arn:aws:iam::<ACCOUNT_ID>:role/<ROLE_NAME>`.
        * Audience: Enter `sts.amazonaws.com`. This value must match the `accounts.google.com:aud` condition in the IAM role trust policy.
        * Identifier: In the **Copy service account identifier** section, click **Identifier** to copy the Cortex XSIAM service account identifier for the `accounts.google.com:sub` condition in the IAM role trust policy.
      * When setting an Access Key, set these parameters.
        * AWS Client ID: Specify the Access key ID, which you received when you configured access keys for the AWS IAM user in AWS.
        * AWS Client Secret: Specify the Secret access key you received when you configured access keys for the AWS IAM user in AWS.
      * When setting an STS AssumeRole, set these parameters.
        * Role ARN: Specify the Role ARN for the assumed role you created for Cortex XSIAM in AWS.
        * External ID: Specify the External ID for the assumed role you created for Cortex XSIAM in AWS.
      *   Log Type: Select Audit Logs to configure your log collection to receive audit logs from Amazon S3 via AWS CloudTrail. When configuring audit log collection, the following additional field is displayed for Enhanced Cloud Protection.

          You can Normalize and enrich audit logs by selecting the checkbox. If selected, Cortex XSIAM stitches Amazon S3 audit logs with other Cortex XSIAM authentication stories across all cloud providers using the same format, which you can query with XQL Search using the `cloud_audit_logs` dataset.
   4.  Click **Test** to validate access, and then click **Enable**. For Workload Federated Identity, the **Test** button isn't available, so click **Enable**.

       Once events start to come in, a green check mark appears underneath the Amazon S3 configuration with the number of logs received.
