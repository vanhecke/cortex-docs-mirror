# Create an assumed role
> Learn more about creating an assumed role in Cortex.
Applies to: XSIAM XDR CLOUD-RT
src: cortex-xsiam/configure-cortex-xsiam/cortex-xsiam-data-sources/vendor-specific-data-sources-and-connectors/amazon/amazon-s3/create-an-assumed-role, cortex-xdr/configure-cortex-xdr/cortex-xdr-data-sources/vendor-specific-data-sources/amazon/amazon-s3/create-an-assumed-role, cortex-cloud-runtime-security/cortex-cloud-data-sources-and-connectors/vendor-specific-data-sources/amazon/amazon-s3/create-an-assumed-role

If you do not designate a separate AWS IAM user to provide access to Cortex to your logs and to perform API operations, you can create an assumed role in AWS to delegate permissions to a Cortex AWS service. This role grants Cortex access to your logs. For more information, see [Creating a role to delegate permissions to an AWS service](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_create_for-service.html).

When setting up any type of Amazon S3 Collector in Cortex, these instructions explain setting up an Assumed Role.

If you use the **Workload Federated Identity** authentication method instead, see [Create a Workload Federated Identity role](create-a-workload-federated-identity-role.md).

**Note:**
**Prerequisite**

You need ensure you have an Amazon S3 bucket and Amazon Simple Queue Service (SQS) already configured as it's needed to configure an IAM policy. The S3 bucket and SQS required depends on how you plan to configure your Amazon S3 data source:

* When using a CloudFormation script provided by Cortex to configure Amazon S3 with SQS notifications, you'll need to either:
  * Use the out-of-the-box Amazon S3 bucket and Amazon Simple Queue Service (SQS), whose names change according to the Amazon S3 log type you are defining.
  * Create a new S3 bucket and SQS according to your system requirements.
* When configuring data collection from Amazon S3 manually, create a S3 bucket and SQS according to your system requirements.

When creating the S3 bucket and SQS, follow any other relevant instructions provided, for example in the prerequisite section, for the specific type of Amazon S3 data you want to ingest in the relevant topic.

1. Log in to the AWS Management Console, and open the IAM console to create a policy in the same region as your AWS account.
   1. In the navigation pane on the left, select Access Management → Policies, and click Create policy.
   2. For the Policy editor, select the JSON tab.
   3.  Copy the following JSON policy and paste it within the editor window.

       The **`<s3-arn>`** and **`<sqs-arn>`** are placeholders. These are filled out using the S3 bucket and SQS that you configured in the prerequisite steps above.

       **Note**

- You can retrieve your bucket’s ARN by opening the [Amazon S3 Console](https://console.aws.amazon.com/s3/) in a browser window. In the Buckets section, select the bucket, click Copy ARN, and paste the ARN in the field.

[only XSIAM]

- You can retrieve the SQS queue ARN by opening another instance of the AWS Management Console in a browser window, and opening the [Amazon SQS Console](https://console.aws.amazon.com/sqs/), and selecting the Amazon SQS that you created. In the Details section, under ARN, click the copy icon ([icon: copy icon])), and paste the ARN in the field.

[/only]

[only XDR CLOUD-RT]

- You can retrieve the SQS queue ARN by opening another instance of the AWS Management Console in a browser window, and opening the [Amazon SQS Console](https://console.aws.amazon.com/sqs/), and selecting the Amazon SQS that you created. In the Details section, under ARN, click the copy icon ([[icon: copy icon]](https://docs-cortex.paloaltonetworks.com/viewer/attachment/GD6sG6FlxDWxAn13_eZuUQ/dRSOXUTyrrsAEMvDF7ziYg-GD6sG6FlxDWxAn13_eZuUQ))), and paste the ARN in the field.

[/only]

       ```
       {
           "Version": "2012-10-17",
           "Statement": [
               {
                   "Effect": "Allow",
                   "Action": "s3:GetObject",
                   "Resource": "<s3-arn>/*"
               },
               {
                   "Effect": "Allow",
                    "Action": [
                       "sqs:ReceiveMessage",
                       "sqs:DeleteMessage",
                       "sqs:ChangeMessageVisibility",
                       "sqs:GetQueueAttributes"
                   ],
                   "Resource": "<sqs-arn>"
               }
           ]
       }
       ```
   4. Click Next.
   5. Review and create the policy.
2.  Create a role for Cortex in the IAM console of the AWS Management Console.

    **Note**
For more information, see the [AWS instructions](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_create_for-service.html).

[only XSIAM]

    1. In the navigation pane on the left, select Access Management → Roles, and click Create role.
    2.  Select trusted entity, and use the following values and options when creating the role:

        * Trusted entity type: Select Custom trust policy.
        * Custom trust policy: On the right pane, configure the following settings.
          * Under Edit statement → Read or write, verify the AssumeRole is selected.
          *   Add a principle by clicking Add and setting the following:

[/only]

[only XDR CLOUD-RT]

    1. In the navigation pane on the left, select Access Management → Roles, and click Create role.
    2. Select trusted entity, and use the following values and options when creating the role:
       * Trusted entity type: Select Custom trust policy.
       * Custom trust policy: On the right pane, configure the following settings.
         * Under Edit statement → Read or write, verify the AssumeRole is selected.
         *   Add a principle by clicking Add and setting the following:

[/only]

              * Principal type: Select AWS account and root user.
              * ARN: Replace (Account) with the Account ID 006742885340. When using a Cortex FedRAMP environment, specify the Account ID as 685269782068.

              When you are finished, click Add principal.
          *   Add a condition for an External ID by clicking Add and setting the following:

              * Condition key: Select sts:ExternalId.
              * Qualifier: Select Default.
              * Operator: Select StringEquals.
              * Value: Enter the value of the External ID, a unique alphanumeric string, by generating a secure UUIDv4 using an [Online UUID Generator](https://www.uuidgenerator.net/version4). Copy the External ID as you will use this when configuring the Amazon S3 Collector in Cortex.

[only XSIAM]

              When you are finished, click Add condition.

    3.  Click Next and add permissions by selecting the policy you created.

3.  Click Next to name, review, and create.

    * Role name: Specify a name for the new role, and click Create role.

4. Copy the Policy ARN and Role ARN for future use by opening the policy and role that you created.
5.  Continue with the task for the applicable Amazon S3 logs you want to configure.

    The following types of logs are available.

    * [Ingest network flow logs from Amazon S3](ingest-network-flow-logs-from-amazon-s3.md).
    * [Ingest network Route 53 logs from Amazon S3](ingest-network-route-53-logs-from-amazon-s3.md)
    * [Ingest audit logs from AWS Cloud Trail](ingest-audit-logs-from-aws-cloudtrail.md).
    * [Ingest generic logs from Amazon S3](ingest-generic-logs-from-amazon-s3.md).

[/only]

[only XDR CLOUD-RT]

             When you are finished, click Add condition.\

    3. Click Next and add permissions by selecting the policy you created.
3. Click Next to name, review, and create.
   * Role name: Specify a name for the new role, and click Create role.
4. Copy the Policy ARN and Role ARN for future use by opening the policy and role that you created.
5.  Continue with the task for the applicable Amazon S3 logs you want to configure.

    The following type of logs are available.

[/only]

[only XDR]

    * [Ingest network flow logs from Amazon S3](ingest-network-flow-logs-from-amazon-s3.md).
    * [Ingest network Route 53 logs from Amazon S3](ingest-network-route-53-logs-from-amazon-s3.md).
    * [Ingest audit logs from AWS Cloud Trail](ingest-audit-logs-from-aws-cloudtrail.md).

[/only]

[only CLOUD-RT]

    * [Ingest network flow logs from Amazon S3](https://docs-cortex.paloaltonetworks.com/r/GD6sG6FlxDWxAn13_eZuUQ/PtWIGskrADBpQmlAoCfmIA).
    * [Ingest network Route 53 logs from Amazon S3](https://docs-cortex.paloaltonetworks.com/r/GD6sG6FlxDWxAn13_eZuUQ/vZhsfjpFkHjckgrdMBMNVg)
    * [Ingest audit logs from AWS Cloud Trail](https://docs-cortex.paloaltonetworks.com/r/GD6sG6FlxDWxAn13_eZuUQ/hRr668Ub41WtkYoQZkcnOw).
    * [Ingest generic logs from Amazon S3](https://docs-cortex.paloaltonetworks.com/access?ft:baseId=UUID-d5ace3ce-5a93-86f4-55f2-4943fbf09cbe).

[/only]
