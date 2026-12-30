# Grant cross-account KMS key access for Control Tower BYOB log collection

Path: Cortex Cloud Runtime Security > Onboard and Configure > Deployment steps and checklist > Cloud service provider (CSP) onboarding > Amazon Web Services cloud onboarding > Grant cross-account KMS key access for Control Tower BYOB log collection
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-runtime-security/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/amazon-web-services-cloud-onboarding/grant-cross-account-kms-key-access-for-control-tower-byob-log-collection
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-posture-management/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/amazon-web-services-cloud-onboarding/grant-cross-account-kms-key-access-for-control-tower-byob-log-collection
Applies to: Cortex Cloud
Products: cortex-cloud, cortex-cloud-runtime
Summary: Learn how to configure cross-account AWS KMS key permissions for Cortex Control Tower BYOB log collection. Step-by-step guide to updating KMS key policies.

This procedure is required if you are using custom Control Tower (BYOB) log collection and you choose to encrypt your logs with a KMS key.

When a KMS key and the accessing IAM role reside in different AWS accounts, AWS requires a two-way trust handshake to authorize access:

* IAM side (Automated): The Cortex Cloud CloudFormation template automatically attaches `kms:Decrypt` permissions for your specified key ARN to the `cortex-logs-ingestion-access-*` role in the Log Archive account.
* KMS key policy side (Manual): You must update the KMS key's resource policy to explicitly trust and allow the Cortex Cloud IAM role in the Log Archive account to perform the `kms:Decrypt` action.

> **Note:** #### Prerequisites
>
> **Note:** Before you begin, retrieve and note the following values:
>
> **Note:** * **Logging account ID**: The 12-digit AWS account ID of your logging account where the Cortex IAM role is deployed.
> * Cortex role name: The exact name of the IAM role created by the Cortex Cloud CloudFormation template in the Log Archive account (e.g., `cortex-logs-ingestion-access-*`). You can retrieve this from the **Outputs** tab of the deployed CloudFormation stack.
> **Note:** * KMS key ID or ARN: The identifier of the KMS key used to encrypt your Control Tower S3 bucket.

1. Sign in to the AWS Management Console of the Management account where the KMS key resides.
2. Navigate to **Key Management Service (KMS) > Customer managed keys**.
3. Select the KMS key used to encrypt your Control Tower S3 bucket.
4. Select the **Key policy** tab, then click **Edit**.
5. In the JSON editor, locate the closing bracket (`]`) of the `Statement` array.
6.  Append a comma (`,`) to the statement immediately preceding the closing bracket, then paste the following block:

    ```json
    {
      "Sid": "AllowCortexCrossAccountKmsDecrypt",
      "Effect": "Allow",
      "Principal": {
        "AWS": "arn:aws:iam::<LOGGING_ACCOUNT_ID>:role/<cortex-logs-ingestion-access-*>"
      },
      "Action": "kms:Decrypt",
      "Resource": "*"
    }
    ```

    Where:

    * `<LOGGING_ACCOUNT_ID>` is your 12-digit Log Archive account ID.
    * `<cortex-logs-ingestion-access-*>` is the full name of your Cortex IAM role.
7. Click **Save changes**.

### Verify connection

Once the key policy is updated, verify that Cortex Cloud can successfully decrypt and ingest the logs:

1. Log in to Cortex Cloud.
2. Navigate to **Settings > Data Sources & Integrations > Cloud Accounts**.
3. Locate your cloud instance and verify that the Audit Log status indicator is green.

Troubleshooting: If the status indicator remains red, verify that both the Log Archive account ID and the Cortex IAM role name in your KMS key policy statement match the values listed in your CloudFormation stack outputs exactly.
