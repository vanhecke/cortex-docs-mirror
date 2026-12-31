# Forward notifications to Amazon S3
> Configure Cortex notification forwarding to Amazon S3 with Cortex Gateway egress, AWS IAM roles, bucket permissions, and file rollup.
Applies to: XSIAM XDR CLOUD-PM CLOUD-RT DSPM AGENTIX
Topics: data-retention
src: cortex-xsiam/onboard-cortex-xsiam/post-deployment/data-and-log-forwarding/forward-logs-and-data-from-cortex-xsiam-to-external-services/configure-external-applications-for-forwarding/forward-notifications-to-amazon-s3, cortex-xdr/onboard-cortex-xdr/post-deployment-steps/set-up-your-environment/data-and-log-forwarding/forward-logs-and-data-from-cortex-xdr-to-external-services/configure-external-applications-for-forwarding/forward-notifications-to-amazon-s3, cortex-cloud-posture-management/onboard-and-configure/post-deployment-steps/set-up-your-environment/data-and-log-forwarding/forward-logs-and-data-from-cortex-cloud-to-external-services/configure-external-applications-for-forwarding/forward-notifications-to-amazon-s3, cortex-cloud-runtime-security/onboard-and-configure/post-deployment-steps/set-up-your-environment/data-and-log-forwarding/forward-logs-and-data-from-cortex-cloud-to-external-services/configure-external-applications-for-forwarding/forward-notifications-to-amazon-s3, data-security-documentation/onboard-and-configure/post-onboarding/set-up-your-environment/data-and-log-forwarding/forward-logs-and-data-from-cortex-cloud-to-external-services/configure-external-applications-for-forwarding/forward-notifications-to-amazon-s3, cortex-agentix/onboard-cortex-agentix/post-deployment-steps/log-forwarding/forward-logs-and-data-from-cortex-agentix-to-external-services/configure-external-applications-for-forwarding/forward-notifications-to-amazon-s3

### Create the S3 bucket

1. Log in to your AWS Management Console.
2. Navigate to S3 and click **Create bucket**.
3. Enter a unique bucket name and select the AWS Region. Note the region, as you will need it later.
4. Verify **Block all public access** is turned on for security.

### Configure egress in Cortex Gateway

Before forwarding cases or issues to Amazon S3, you need to configure egress. Only a user with Account Admin or Instance Admin permissions can configure egress.

[only XSIAM XDR CLOUD-RT AGENTIX]

To configure egress, you must enter the bucket name. For example, if the full path is `s3://parent-bucket-name/child-bucket/`, enter `parent-bucket-name`.

[/only]

[only CLOUD-PM DSPM]

**Warning:**
To configure egress, you must enter the bucket name. For example, if the full path is `s3://parent-bucket-name/child-bucket/`, enter `parent-bucket-name`.

[/only]

1. In the Cortex Gateway, go to **Permission Management** → **Egress Configurations** → **Path**.
2. Select the account name and tenant.
3. In the Flow field, select **External Storage: AWS S3**.
4. Enter the exact `<bucket_name>`. For example, `my-example-bucket`. Do not include subfolders.
5. Add the configuration.

### Generate the authorized party ID

[only XSIAM AGENTIX]

1. In Cortex, go to **Settings** → **Configurations** → **Integrations** → **External Applications** → **Add Application** and select **Amazon S3**.
2. Enter the S3 URI.
3. Click **Verify**. If egress has not been configured in the Cortex Gateway, verification will fail, and a message will display that the endpoint does not match any approved routes.
4. After verification is successful, an authorized party ID is generated. Copy this ID for your AWS configuration.
5. Leave this page open to complete the application configuration after configuring the IAM role and permissions in AWS.

[/only]

[only XDR CLOUD-PM CLOUD-RT DSPM]

1. In Cortex, go to **Settings** → **Configurations** → **Integrations** → **External Applications** → **Add Application** and select **Amazon S3**.
2. Enter the S3 URI.
3. Click **Verify**. If egress has not been configured in the Cortex Gateway, verification will fail and a message will display that the endpoint does not match any approved routes.
4. After verification is successful, an authorized party ID is generated. Copy this ID for your AWS configuration.
5. Leave this page open to complete the application configuration after configuring the IAM role and permissions in AWS.

[/only]

### Configure the IAM role and permissions in AWS

[only XSIAM XDR CLOUD-RT AGENTIX]

Cortex needs permission to assume a role in your account.

[/only]

[only CLOUD-PM DSPM]

**Note:**
Cortex needs permission to assume a role in your account.

[/only]

1.  In AWS, go to **IAM** → **Roles** → **Create role**, select Custom trust policy, and enter the Trusted Entity JSON, replacing the sub condition with your Authorized party ID. The following is an example:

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
2.  Create and attach a policy granting permissions.

    The policy must allow `s3:PutObject` and `s3:ListBuckets`. Verify the resource matches your exact bucket name, formatted as `arn:aws:s3:::your-bucket-name/*`. The following is an example:
<pre class="language-programlisting">`{
      "Version": "2012-10-17",
      "Statement": [
        {
          "Sid": "Statement1",
          "Effect": "Allow",
          "Action": [
            "s3:PutObject",
            "s3:ListBuckets"
          ],
          "Resource": [
            "arn:aws:s3:::&#x3C;your-bucket-name>/*"
          ]
        }
      ]
    }
    `</pre>

[/only]

[only CLOUD-PM DSPM AGENTIX]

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
2.  Create and attach a policy granting permissions.

### Note
The policy must allow `s3:PutObject` and `s3:ListBuckets`. Verify the resource matches your exact bucket name, formatted as `arn:aws:s3:::your-bucket-name/*`. The following is an example:
<pre class="language-json">`{
      "Version": "2012-10-17",
      "Statement": [
        {
          "Sid": "Statement1",
          "Effect": "Allow",
          "Action": [
            "s3:PutObject",
            "s3:ListBuckets"
          ],
          "Resource": [
            "arn:aws:s3:::&#x3C;your-bucket-name>/*"
          ]
        }
      ]
    }
    `</pre>

[/only]

### Complete external application configuration in Cortex

1. Go back to Cortex and enter the instance name and an optional description.
2. Select **IAM Role** as the connection method and paste the Role ARN (Amazon Resource Name) from the role you created.
3. Enter the AWS region. The region you select must exactly match the bucket's region in AWS.
4.  Select the file rollup time to collect data (cases or issues) before sending. The default is one hour. This is the maximum duration the system collects data before writing to a new file in Amazon S3.

[only XSIAM XDR CLOUD-PM CLOUD-RT AGENTIX]

### Note
The first message is always sent immediately, and the selected rollup time applies to all subsequent data.

[/only]

[only DSPM]

### Note
The first message is always sent immediately, and the selected rollup time applies to all subsequent data

[/only]

5. Click **Test** to verify Cortex can write a test object, then click **Connect**.

### Configure notification forwarding

Follow the instructions for [Configure notification forwarding](../configure-notification-forwarding.md).
