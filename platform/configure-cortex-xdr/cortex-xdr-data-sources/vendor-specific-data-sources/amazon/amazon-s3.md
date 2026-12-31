# Amazon S3
> Use Amazon S3 data in Cortex.
Applies to: XDR CLOUD-RT
Other versions: XSIAM `../../../../configure-cortex-xsiam/cortex-xsiam-data-sources/vendor-specific-data-sources-and-connectors/amazon/amazon-s3.md`
src: cortex-xdr/configure-cortex-xdr/cortex-xdr-data-sources/vendor-specific-data-sources/amazon/amazon-s3, cortex-cloud-runtime-security/cortex-cloud-data-sources-and-connectors/vendor-specific-data-sources/amazon/amazon-s3

You can configure collecting Amazon S3 logs using a standard data source or content pack integration (onboarded prior to July 26, 2026):

| Amazon S3 vendor | Description |
|---|---|
| Standard data source overview | Forward different types of logs to Cortex from Amazon Simple Storage Service (Amazon S3) using the Amazon S3 data source. |
| Links to standard data source instructions | The following types of logs can be ingested from Amazon S3:

- **Audit logs**: See [Ingest audit logs from AWS Cloud Trail](../../../../configure-cortex-xsiam/cortex-xsiam-data-sources/vendor-specific-data-sources-and-connectors/amazon/amazon-s3/ingest-audit-logs-from-aws-cloudtrail.md)

- **Flow logs**: See [Ingest network flow logs from Amazon S3](../../../../configure-cortex-xsiam/cortex-xsiam-data-sources/vendor-specific-data-sources-and-connectors/amazon/amazon-s3/ingest-network-flow-logs-from-amazon-s3.md)

[only CLOUD-RT]

- **Generic logs**: See [Ingest generic logs from Amazon S3](../../../../configure-cortex-xsiam/cortex-xsiam-data-sources/vendor-specific-data-sources-and-connectors/amazon/amazon-s3/ingest-generic-logs-from-amazon-s3.md)

- **BeyondTust Privilege Management Cloud logs**: [See BeyondTrust Privilege Management Cloud](../beyondtrust-privilege-management-cloud.md)

[/only]

- **Route 53 logs**: See [Ingest network Route 53 logs from Amazon S3](../../../../configure-cortex-xsiam/cortex-xsiam-data-sources/vendor-specific-data-sources-and-connectors/amazon/amazon-s3/ingest-network-route-53-logs-from-amazon-s3.md)

Configuring these types of Amazon S3 logs can include following these instructions:

- [Create an assumed role](../../../../configure-cortex-xsiam/cortex-xsiam-data-sources/vendor-specific-data-sources-and-connectors/amazon/amazon-s3/create-an-assumed-role.md)

- [Create a Workload Federated Identity role](../../../../configure-cortex-xsiam/cortex-xsiam-data-sources/vendor-specific-data-sources-and-connectors/amazon/amazon-s3/create-a-workload-federated-identity-role.md)

- [Configure data collection from Amazon S3 manually](../../../../configure-cortex-xsiam/cortex-xsiam-data-sources/vendor-specific-data-sources-and-connectors/amazon/amazon-s3/configure-data-collection-from-amazon-s3-manually.md)

|
| Links to content pack/integration details (onboarded prior to July 26, 2026) |

- The [AWS - S3](https://cortex.marketplace.pan.dev/marketplace/details/AWSS3) content pack provides integration with the Amazon Web Services Simple Storage Service (S3) for management, security controls, and visibility of stored objects. It includes the following integration:

- [AWS - S3](https://xsoar.pan.dev/docs/reference/integrations/aws---s3): Use this integration to manage Amazon Web Services Simple Storage Service (S3) objects and security configurations, including listing contents, setting encryption, and blocking public access. Commands are included for fetching bucket encryption status (**`aws-s3-get-bucket-encryption`**), controlling public access settings (**`aws-s3-put-public-access-block`**, **`aws-s3-get-public-access-block`**), and listing objects within a bucket, with support for pagination, delimiters, and prefixes (**`aws-s3-list-objects`**), alongside core support for authentication using AWS STS session tokens.

- The [AWS - Route53](https://cortex.marketplace.pan.dev/marketplace/details/AWSRoute53) content pack provides an interface to manage the Amazon Web Services managed Cloud DNS service. It includes the following integration:

- [AWS - Route53](https://xsoar.pan.dev/docs/reference/integrations/aws---route53): Use this integration to manage the Amazon Web Services managed Cloud DNS service. Commands included allow users to list resource record sets, address issues such as when a set is missing its TTL value, and manage configurations related to AWS authentication like STS endpoint resolution logic.

- The [AWS - CloudTrail](https://cortex.marketplace.pan.dev/marketplace/details/AWSCloudTrail) content pack provides functionality for interacting with an AWS CloudTrail trail via automation and includes rules for parsing and modeling ingested audit logs. It also includes the following integration:

- [AWS - CloudTrail](https://xsoar.pan.dev/docs/reference/integrations/aws---cloud-trail): Use this integration to interact with a CloudTrail trail on AWS via playbooks and the Playground. It includes commands that enable retrieving information about the trail status using **`aws-cloudtrail-get-trail-status`**, and manage authentication configurations like specifying the AWS STS endpoint resolution logic.

|
