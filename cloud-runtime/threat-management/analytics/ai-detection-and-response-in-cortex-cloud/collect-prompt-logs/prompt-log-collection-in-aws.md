---
description: Configure prompt log collection for supported AWS AI services.
tags:
  - cortex-cloud-runtime
  - cortex-cloud
---

# Prompt log collection in AWS

Amazon Bedrock allows you to save prompt logs to Amazon S3 or Amazon CloudWatch. For details on how to configure invocation logging using CloudWatch Logs or Amazon S3, see the AWS documentation: [Model invocation logging](https://docs.aws.amazon.com/bedrock/latest/userguide/model-invocation-logging.html).

**Ingest prompt logs from Amazon S3**

For instructions on ingesting prompt logs from Amazon S3, see [Ingest generic logs from Amazon S3](../../../../cortex-cloud-data-sources-and-connectors/vendor-specific-data-sources/amazon/amazon-s3/ingest-generic-logs-from-amazon-s3). In step 7, select **Prompt logs** as the log type.

**Ingest prompt logs from Amazon CloudWatch**

For instructions on ingesting prompt logs from Amazon CloudWatch, see Ingest logs from Amazon CloudWatch. In step 1.d, select **Prompt logs** as the log type.
