---
tags:
  - cortex-cloud
---

# Phase 3: Complete the onboarding wizard in Cortex

After creating all AWS resources, provide the following details in the Cortex AWS onboarding wizard. These details correspond to the data that the automated CloudFormation flow sends via its Lambda callback:

Account details:

| Field                  | Value                                                                                             | How to Retrieve                                                                |
| ---------------------- | ------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------ |
| Organization ID        | Root ID of your AWS organization, such as `r-ab12`, not the AWS Organization ID (`o-` prefix)     | `aws organizations list-roots --query 'Roots[0].Id' --output text`             |
| Organizational Unit ID | (Organizational unit scope only) ID of the target organizational unit, such as `ou-ab12-cdef3456` | `aws organizations list-organizational-units-for-parent --parent-id <root-id>` |
| Account ID             | Your 12-digit AWS account ID                                                                      | `aws sts get-caller-identity --query Account --output text`                    |

Credentials:

| Field       | Value                                      | How to Retrieve                                                                                                               |
| ----------- | ------------------------------------------ | ----------------------------------------------------------------------------------------------------------------------------- |
| Role ARN    | ARN of the Cortex Platform Role (Step 2.2) | `aws iam get-role --role-name "${CORTEX_ROLE_NAME}" --query Role.Arn --output text`                                           |
| External ID | The ExternalID that you chose              | The `EXTERNAL_ID` value that you set in [Set up your variables](../phase-2-provision-the-aws-resources#set-up-your-variables) |

Audit log collection (BYOB) resources:

| Field               | Value                                           | How to Retrieve                                                                         |
| ------------------- | ----------------------------------------------- | --------------------------------------------------------------------------------------- |
| SQS Queue URL       | URL of the CloudTrail logs SQS queue (Step 2.3) | `aws sqs get-queue-url --queue-name "${SQS_QUEUE_NAME}" --query QueueUrl --output text` |
| CloudTrail Role ARN | ARN of the CloudTrail read role (Step 2.6)      | `aws iam get-role --role-name "${LOGS_ROLE_NAME}" --query Role.Arn --output text`       |

Scanner (optional):

| Field               | Value                                 | How to Retrieve                                                                                                                       |
| ------------------- | ------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------- |
| Scanner Role ARN    | ARN of the Scanner Role (Step 2.7)    | `aws iam get-role --role-name "${SCANNER_ROLE_NAME}" --query Role.Arn --output text`                                                  |
| Scanner External ID | The scanner ExternalID that you chose | The `SCANNER_EXTERNAL_ID` value that you set in [Set up your variables](../phase-2-provision-the-aws-resources#set-up-your-variables) |

### Quick retrieval script

You can use the following script to retrieve all of the required details at once:

```shell
echo "=== Details to provide to Cortex ==="
echo ""
echo "Account ID:             ${AWS_ACCOUNT_ID}"
echo "Organization root ID:   $(aws organizations list-roots --query 'Roots[0].Id' --output text)"
echo "Role ARN:               $(aws iam get-role --role-name "${CORTEX_ROLE_NAME}" --query Role.Arn --output text)"
echo "External ID:            ${EXTERNAL_ID}"
echo "SQS Queue URL:          $(aws sqs get-queue-url --queue-name "${SQS_QUEUE_NAME}" --query QueueUrl --output text)"
echo "CloudTrail Role ARN:    $(aws iam get-role --role-name "${LOGS_ROLE_NAME}" --query Role.Arn --output text)"

# If using outpost scanning:
# echo "Scanner Role ARN:       $(aws iam get-role --role-name "${SCANNER_ROLE_NAME}" --query Role.Arn --output text)"
# echo "Scanner External ID:    ${SCANNER_EXTERNAL_ID}"
```

Note: In the automated CloudFormation flow, a Lambda function sends these details to Cortex automatically using a callback URL. In the manual flow, you enter them manually in the Cortex AWS onboarding wizard.

### Format requirements

Ensure the values you provide match the expected formats:

| Field                  | Format                                                                                                                                   |
| ---------------------- | ---------------------------------------------------------------------------------------------------------------------------------------- |
| Account ID             | Exactly 12 digits (e.g., 123456789012)                                                                                                   |
| Organization ID        | Starts with `r-`, followed by lowercase letters, digits, or hyphens, such as `r-ab12`. An AWS Organization ID (`o-` prefix) is rejected. |
| Organizational Unit ID | Starts with `ou-`, followed by lowercase letters, digits, or hyphens, such as `ou-ab12-cdef3456`                                         |
| SQS URL                | https://sqs..amazonaws.com//                                                                                                             |
| Role ARNs              | Valid AWS ARN format: arn:aws:iam:::role/                                                                                                |
