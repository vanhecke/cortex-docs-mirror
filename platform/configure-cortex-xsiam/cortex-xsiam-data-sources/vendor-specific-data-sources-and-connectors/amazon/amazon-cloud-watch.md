# Amazon Cloud Watch
> Use Amazon Cloud Watch data with Cortex XSIAM.
Applies to: XSIAM
src: cortex-xsiam/configure-cortex-xsiam/cortex-xsiam-data-sources/vendor-specific-data-sources-and-connectors/amazon/amazon-cloud-watch

You can configure collecting Amazon CloudWatch logs and data using a standard data source, content pack integration (onboarded prior to July 26, 2026), or connector (onboarded after July 26, 2026):

| Collection Method | Description |
|---|---|
| Standard data source overview | Forward generic and Elastic Kubernetes Service (EKS) logs to Cortex XSIAM from Amazon CloudWatch using the Amazon CloudWatch data source. |
| Link to standard data source instructions | The following types of data can be ingested from Amazon CloudWatch:

- Generic logs of the raw data or in a JSON format from Amazon Kinesis Firehose

- EKS logs are automatically ingested in a JSON format from Amazon Kinesis Firehose

For more information, see [Ingest logs from Amazon CloudWatch](amazon-cloud-watch/ingest-logs-from-amazon-cloudwatch.md).
|
| Links to content pack/integration details (onboarded prior to July 26, 2026) | The [AWS - CloudWatchLogs](https://cortex.marketplace.pan.dev/marketplace/details/AWSCloudWatchLogs) content pack facilitates interaction with the Amazon Web Services CloudWatch Logs service. It contains the following integration:

- [AWS - CloudWatchLogs](https://xsoar.pan.dev/docs/reference/integrations/aws---cloud-watch-logs): Use this integration to monitor, store, and access your log files from AWS Elastic Compute Cloud (Amazon EC2) instances, AWS CloudTrail, AWS Route 53, and other sources. You can then retrieve the associated log data from CloudWatch Logs. It contains commands for managing log streams and log groups, including creating, deleting, filtering, and describing log streams and log groups.

For detailed instructions about setting up authentication, see [AWS Integrations - Authentication](https://xsoar.pan.dev/docs/reference/articles/aws-integrations---authentication).
|
| Link to connector (onboarded after July 26, 2026) | [AWS Automation and Collection](aws-automation-and-collection.md) |
