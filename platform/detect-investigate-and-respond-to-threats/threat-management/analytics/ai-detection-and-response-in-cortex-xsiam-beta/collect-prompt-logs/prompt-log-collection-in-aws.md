# Prompt log collection in AWS
> Configure Cortex to collect prompt logs from AWS for AI Detection & Response.
Applies to: XSIAM XDR CLOUD-RT
src: cortex-xsiam/detect-investigate-and-respond-to-threats/threat-management/analytics/ai-detection-and-response-in-cortex-xsiam-beta/collect-prompt-logs/prompt-log-collection-in-aws, cortex-xdr/detect-investigate-and-respond-to-threats/threat-management/analytics/ai-detection-and-response-in-cortex-xdr/collect-prompt-logs/prompt-log-collection-in-aws, cortex-cloud-runtime-security/threat-management/analytics/ai-detection-and-response-in-cortex-cloud/collect-prompt-logs/prompt-log-collection-in-aws

Amazon Bedrock allows you to save prompt logs to Amazon S3 or Amazon CloudWatch. For details on how to configure invocation logging using CloudWatch Logs or Amazon S3, see the AWS documentation: [Model invocation logging](https://docs.aws.amazon.com/bedrock/latest/userguide/model-invocation-logging.html).

**Ingest prompt logs from Amazon S3**

[only XSIAM CLOUD-RT]

For instructions on ingesting prompt logs from Amazon S3, see [Ingest generic logs from Amazon S3](../../../../../configure-cortex-xsiam/cortex-xsiam-data-sources/vendor-specific-data-sources-and-connectors/amazon/amazon-s3/ingest-generic-logs-from-amazon-s3.md). In step 7, select **Prompt logs** as the log type.

[/only]

**Ingest prompt logs from Amazon CloudWatch**

[only XSIAM]

For instructions on ingesting prompt logs from Amazon CloudWatch, see [Ingest logs from Amazon CloudWatch](../../../../../configure-cortex-xsiam/cortex-xsiam-data-sources/vendor-specific-data-sources-and-connectors/amazon/amazon-cloud-watch/ingest-logs-from-amazon-cloudwatch.md). In step 1.d, select **Prompt logs** as the log type.

[/only]

[only CLOUD-RT]

For instructions on ingesting prompt logs from Amazon CloudWatch, see Ingest logs from Amazon CloudWatch. In step 1.d, select **Prompt logs** as the log type.

[/only]
