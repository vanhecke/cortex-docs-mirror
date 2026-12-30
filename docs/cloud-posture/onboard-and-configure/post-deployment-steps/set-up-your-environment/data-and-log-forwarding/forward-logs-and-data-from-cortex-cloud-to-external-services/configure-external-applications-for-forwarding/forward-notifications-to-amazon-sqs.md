# Forward notifications to Amazon SQS

Path: Cortex Cloud Posture Management > onboard and configure > Post-deployment steps > Set up your environment > Data and log forwarding > Forward logs and data from Cortex Cloud to external services > Configure external applications for forwarding > Forward notifications to Amazon SQS
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-posture-management/onboard-and-configure/post-deployment-steps/set-up-your-environment/data-and-log-forwarding/forward-logs-and-data-from-cortex-cloud-to-external-services/configure-external-applications-for-forwarding/forward-notifications-to-amazon-sqs
Source: https://cortex-docs.paloaltonetworks.com/data-security-documentation/onboard-and-configure/post-onboarding/set-up-your-environment/data-and-log-forwarding/forward-logs-and-data-from-cortex-cloud-to-external-services/configure-external-applications-for-forwarding/forward-notifications-to-amazon-sqs
Applies to: Cortex Cloud, Cortex Data Security
Products: cortex-cloud-posture, cortex-cloud
Summary: Forward Cortex Cloud notifications to an Amazon SQS queue.

### Create the SQS queue

Log in to your AWS Management Console and create a new **Standard SQS queue**.

> **Note:** NOTE: Use the default AWS SQS message queue depth (256KB) or higher when creating or editing a standard SQS queue.

***

### Configure egress in Cortex Gateway

Before forwarding cases or issues to Amazon SQS, you need to configure egress. Only a user with Account Admin or Instance Admin permissions can configure egress.

> **Warning:** To configure egress, you need to enter the queue name. For example, if the full URL is https://sqs.region.amazonaws.com/account-id/queue-name, enter only `queue-name`.

1. In the Cortex Gateway, go to **Permission Management** → **Egress Configurations** → **Path**.
2. Select the account name and tenant.
3. In the Flow field, select **External storage: AWS SQS**.
4. Enter the exact \<queue_name>. For example, `my-example-queue`. Note that the path does not include HTTP or HTTPS.
5. Add the configuration.

***

### Generate the authorized party ID

1. In Cortex Cloud, go to **Settings** → **Configurations** → **Integrations** → **External Applications** → **Add Application** and select **Amazon SQS**.
2. Enter the queue URL from Amazon SQS. Use the URL format rather than the ARN for this specific field.
3. Click **Verify**. If egress has not been configured in the Cortex Gateway, verification will fail and a message will display that the endpoint does not match any approved routes.
4. After verification is successful, an authorized party ID is generated. Copy this ID for your AWS configuration.
5. Leave this page open to complete the application configuration.

***

### Configure the IAM role and permissions in AWS

> **Note:** Cortex Cloud needs permission to assume a role in your account.

You can authenticate using either an IAM role or IAM access keys.

* **IAM role**:
  *   In AWS, go to **IAM** → **Roles** → **Create role**, select Custom trust policy, and enter the Trusted Entity JSON, replacing the sub condition with your Authorized party ID. The following is an example:

      ```
{
        "Version": "2012-10-17",
        "Statement": [
          {
            "Effect": "Allow",
            "Principal": {
              "Federated": "accounts.google.com"
            },
            "Action": "sts:AssumeRoleWithWebIdentity",
            "Condition": {
              "StringEquals": {
                "accounts.google.com:sub": ""
              }
            }
          }
        ]
      }
      
```
  *   Create and attach a policy granting permissions to access your queue ARN. The policy must allow `sqs:ListQueues` and `sqs:SendMessage`. Verify your resource matches your exact queue ARN. For example:

      ```
{
        "Version": "2012-10-17",
        "Statement": [
          {
            "Sid": "AllowLogsToSQS",
            "Effect": "Allow",
            "Action": [
              "sqs:GetQueueAttributes",
              "sqs:ListQueues",
              "sqs:SendMessage"
            ],
            "Resource": [
              "arn:aws:sqs:::"
            ]
          }
        ]
      }
      
```
* **IAM access keys**: Verify the user associated with the access key and secret key has related permissions to accept the data.

#### Complete external application configuration in Cortex Cloud

1. Go back to Cortex Cloud and enter the instance name and an optional description.
2. Select either **IAM Role** or **IAM Access Keys**.
   * For IAM role, paste the role ARN (Amazon Resource Name) from the role you created.
   * For IAM access keys, enter the access key and secret key.
3. Click **Test** to verify Cortex Cloud can write a test object, then click **Connect**.

***

### Configure notification forwarding

Follow the instructions for [Configure notification forwarding](../configure-notification-forwarding.md).
