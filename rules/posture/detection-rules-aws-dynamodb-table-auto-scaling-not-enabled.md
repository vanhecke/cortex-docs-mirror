# AWS DynamoDB table Auto Scaling not enabled
Sev: Low
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AMAZON_DYNAMODB_TABLE
Clouds: AWS
FID: 60000625
FType: AWS DynamoDB table Auto Scaling not enabled
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-dynamodb-table-auto-scaling-not-enabled

## Description

Auto-scaling is disabled on AWS DynamoDB tables, increasing the risk of performance degradation and unexpected costs. DynamoDB's auto-scaling dynamically adjusts read and write capacity based on real-time demand. Disabling this feature leaves tables vulnerable to performance bottlenecks during traffic surges. Insufficient capacity can lead to request throttling, impacting application availability and user experience. Conversely, over-provisioning without auto-scaling results in unnecessary expense. The impact of this misconfiguration includes application slowdowns or unavailability during peak demand, potentially affecting business operations and user satisfaction. Consistent performance and cost optimization are ensured by enabling auto-scaling, allowing the database to adapt to fluctuating workloads efficiently. Enable auto-scaling on all DynamoDB tables. Regularly monitor auto-scaling metrics to fine-tune settings and ensure optimal performance. Consider implementing CloudWatch alarms to receive notifications of potential capacity issues.

## Remediation

To enable auto-scaling for a DynamoDB table through the AWS Management Console, follow these steps: Sign into the AWS console. Navigate to the DynamoDB console. In the navigation pane, choose 'Tables'. Select the table you want to enable auto-scaling for. Choose the 'Additional settings' tab. In the 'Read/write capacity' section, choose 'Edit'. In the 'Capacity mode' section, choose 'Provisioned'. For 'Table capacity', set 'Auto scaling' to 'On' for read capacity, write capacity, or both. Set the minimum and maximum capacity units, and the target utilization percentage for read and write capacity. Choose 'Save changes'.
