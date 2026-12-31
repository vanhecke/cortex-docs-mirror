# Forward notifications to Amazon SQS
> Configure Cortex notification forwarding to Amazon SQS with Cortex Gateway egress, an AWS SQS queue, IAM role or access keys, and queue permissions.
Applies to: XSIAM XDR CLOUD-PM CLOUD-RT DSPM AGENTIX
Topics: data-retention
src: cortex-xsiam/onboard-cortex-xsiam/post-deployment/data-and-log-forwarding/forward-logs-and-data-from-cortex-xsiam-to-external-services/configure-external-applications-for-forwarding/forward-notifications-to-amazon-sqs, cortex-xdr/onboard-cortex-xdr/post-deployment-steps/set-up-your-environment/data-and-log-forwarding/forward-logs-and-data-from-cortex-xdr-to-external-services/configure-external-applications-for-forwarding/forward-notifications-to-amazon-sqs, cortex-cloud-posture-management/onboard-and-configure/post-deployment-steps/set-up-your-environment/data-and-log-forwarding/forward-logs-and-data-from-cortex-cloud-to-external-services/configure-external-applications-for-forwarding/forward-notifications-to-amazon-sqs, cortex-cloud-runtime-security/onboard-and-configure/post-deployment-steps/set-up-your-environment/data-and-log-forwarding/forward-logs-and-data-from-cortex-cloud-to-external-services/configure-external-applications-for-forwarding/forward-notifications-to-amazon-sqs, data-security-documentation/onboard-and-configure/post-onboarding/set-up-your-environment/data-and-log-forwarding/forward-logs-and-data-from-cortex-cloud-to-external-services/configure-external-applications-for-forwarding/forward-notifications-to-amazon-sqs, cortex-agentix/onboard-cortex-agentix/post-deployment-steps/log-forwarding/forward-logs-and-data-from-cortex-agentix-to-external-services/configure-external-applications-for-forwarding/forward-notifications-to-amazon-sqs

### Create the SQS queue

Log in to your AWS Management Console and create a new **Standard SQS queue**.

[only XSIAM XDR CLOUD-PM CLOUD-RT DSPM]

**Note:**
NOTE: Use the default AWS SQS message queue depth (256KB) or higher when creating or editing a standard SQS queue.

[/only]

[only AGENTIX]

**Note:**
Use the default AWS SQS message queue depth (256KB) or higher when creating or editing a standard SQS queue.

[/only]

### Configure egress in Cortex Gateway

[only XSIAM XDR CLOUD-PM CLOUD-RT DSPM]

Before forwarding cases or issues to Amazon SQS, you need to configure egress. Only a user with Account Admin or Instance Admin permissions can configure egress.

[/only]

[only AGENTIX]

Before forwarding cases or issues to Amazon SQS, configure egress. Only a user with Account Admin or Instance Admin permissions can configure egress.

[/only]

[only XSIAM AGENTIX]

To configure egress, enter the queue name. For example, if the full URL is https://sqs.region.amazonaws.com/account-id/queue-name, enter only `queue-name`.

[/only]

[only XDR CLOUD-RT]

To configure egress, you need to enter the queue name. For example, if the full URL is https://sqs.region.amazonaws.com/account-id/queue-name, enter only `queue-name`.

[/only]

[only CLOUD-PM DSPM]

**Warning:**
To configure egress, you need to enter the queue name. For example, if the full URL is https://sqs.region.amazonaws.com/account-id/queue-name, enter only `queue-name`.

[/only]

1. In the Cortex Gateway, go to **Permission Management** → **Egress Configurations** → **Path**.
2. Select the account name and tenant.
3. In the Flow field, select **External storage: AWS SQS**.
4. Enter the exact \<queue\_name>. For example, `my-example-queue`. Note that the path does not include HTTP or HTTPS.
5. Add the configuration.

### Generate the authorized party ID

1. In Cortex, go to **Settings** → **Configurations** → **Integrations** → **External Applications** → **Add Application** and select **Amazon SQS**.
2. Enter the queue URL from Amazon SQS. Use the URL format rather than the ARN for this specific field.
3. Click **Verify**. If egress has not been configured in the Cortex Gateway, verification will fail and a message will display that the endpoint does not match any approved routes.
4. After verification is successful, an authorized party ID is generated. Copy this ID for your AWS configuration.
5. Leave this page open to complete the application configuration.

### Configure the IAM role and permissions in AWS

[only XSIAM XDR CLOUD-RT AGENTIX]

Cortex needs permission to assume a role in your account.

[/only]

[only CLOUD-PM DSPM]

**Note:**
Cortex needs permission to assume a role in your account.

[/only]

You can authenticate using either an IAM role or IAM access keys.

* **IAM role**:
  *   In AWS, go to **IAM** → **Roles** → **Create role**, select Custom trust policy, and enter the Trusted Entity JSON, replacing the sub condition with your Authorized party ID. The following is an example:

[only XSIAM XDR CLOUD-RT]

      ```programlisting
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
                "accounts.google.com:sub": "<Your_Authorized_Party_ID>"
              }
            }
          }
        ]
      }
      ```
  *   Create and attach a policy granting permissions to access your queue ARN. The policy must allow `sqs:ListQueues` and `sqs:SendMessage`. Verify your resource matches your exact queue ARN. For example:

      ```programlisting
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
              "arn:aws:sqs:<region>:<account_id>:<queue_name>"
            ]
          }
        ]
      }
      ```
* **IAM access keys**: Verify the user associated with the access key and secret key has related permissions to accept the data.

[/only]

[only CLOUD-PM DSPM]

      <pre class="language-json" data-title="Trusted entity policy">`{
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
                "accounts.google.com:sub": "&#x3C;Your_Authorized_Party_ID>"
              }
            }
          }
        ]
      }
      `</pre>
  *   Create and attach a policy granting permissions to access your queue ARN. The policy must allow `sqs:ListQueues` and `sqs:SendMessage`. Verify your resource matches your exact queue ARN. For example:

      <pre class="language-json" data-title="SQS permissions policy">`{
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
              "arn:aws:sqs:&#x3C;region>:&#x3C;account_id>:&#x3C;queue_name>"
            ]
          }
        ]
      }
      `</pre>
* **IAM access keys**: Verify the user associated with the access key and secret key has related permissions to accept the data.

[/only]

[only AGENTIX]

      ```json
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
                "accounts.google.com:sub": "<Your_Authorized_Party_ID>"
              }
            }
          }
        ]
      }
      ```
  *   Create and attach a policy granting permissions to access your queue ARN. The policy must allow `sqs:ListQueues` and `sqs:SendMessage`. Verify your resource matches your exact queue ARN. For example:

      ```json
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
              "arn:aws:sqs:<region>:<account_id>:<queue_name>"
            ]
          }
        ]
      }
      ```
* **IAM access keys**: Verify the user associated with the access key and secret key has related permissions to accept the data.

[/only]

### Complete external application configuration in Cortex

[only XSIAM XDR CLOUD-PM CLOUD-RT DSPM]

1. Go back to Cortex and enter the instance name and an optional description.
2. Select either **IAM Role** or **IAM Access Keys**.
   * For IAM role, paste the role ARN (Amazon Resource Name) from the role you created.
   * For IAM access keys, enter the access key and secret key.
3. Click **Test** to verify Cortex can write a test object, then click **Connect**.

[/only]

[only AGENTIX]

1. Go back to Cortex AgentiXand enter the instance name and an optional description.
2. Select either **IAM Role** or **IAM Access Keys**.
   * For IAM role, paste the role ARN (Amazon Resource Name) from the role you created.
   * For IAM access keys, enter the access key and secret key.
3. Click **Test** to verify Cortex AgentiX can write a test object, then click **Connect**.

[/only]

### Configure notification forwarding

Follow the instructions for [Configure notification forwarding](../configure-notification-forwarding.md).
