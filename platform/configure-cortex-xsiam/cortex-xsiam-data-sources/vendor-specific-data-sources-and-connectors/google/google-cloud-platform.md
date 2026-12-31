# Google Cloud Platform
> Use Google Cloud Platform data with Cortex.
Applies to: XSIAM XDR CLOUD-RT
src: cortex-xsiam/configure-cortex-xsiam/cortex-xsiam-data-sources/vendor-specific-data-sources-and-connectors/google/google-cloud-platform, cortex-xdr/configure-cortex-xdr/cortex-xdr-data-sources/vendor-specific-data-sources/google/google-cloud-platform, cortex-cloud-runtime-security/cortex-cloud-data-sources-and-connectors/vendor-specific-data-sources/google/google-cloud-platform

[only XSIAM]

You can configure collecting Google Cloud Platform (GCP) logs using a standard data source, Cloud Service Provider (CSP) onboarding data source, content pack integration (onboarded prior to July 26, 2026), or connector (onboarded after July 26, 2026):

| Collection Method | Description |
|---|---|
| Standard data source overview | If you use the Pub/Sub messaging service from Google Cloud Platform (GCP), forward logs and data to Cortex XSIAM from your GCP instance using the Google Cloud Platform data source. |
| Link to standard data source instructions | The following types of logs can be ingested from Google Cloud Platform:

[/only]

[only XDR CLOUD-RT]

You can configure collecting Google Cloud Platform (GCP) logs using a standard data source, Cloud Service Provider (CSP) onboarding data source, or content pack integration (onboarded prior to July 26, 2026):

| Google Cloud Platform vendor | Description |
|---|---|
| Standard data source overview | If you use the Pub/Sub messaging service from Google Cloud Platform (GCP), forward logs and data to Cortex from your GCP instance using the Google Cloud Platform data source. |
| Link to standard data source instructions | The following types of logs can be ingested from Google Cloud Platform:

[/only]

- Audit logs, including Google Kubernetes Engine (GKE) audit logs.

- Generic logs

- Google Cloud DNS logs

- Network flow logs

[only XSIAM XDR]

For more information, see [Ingest logs and data from a GCP Pub/Sub](google-cloud-platform/ingest-logs-and-data-from-a-gcp-pub-sub.md).
|
| Link to full configuration Cloud Service Provider (CSP) onboarding data source instructions | [Onboard Google Cloud Platform](../../cloud-service-provider-csp-onboarding/google-cloud-platform-cloud-onboarding/onboard-google-cloud-platform.md) |
| Link to basic configuration Cloud Service Provider (CSP) onboarding data source instructions for Cortex NG SIEM, Cortex Enterprise license, and Cortex Enterprise+ licenses. | [How to onboard GCP with foundational configuration](../../cloud-service-provider-csp-onboarding/google-cloud-platform-cloud-onboarding/how-to-onboard-gcp-with-foundational-configuration.md) |
| Links to content pack/ integration details (onboarded prior to July 26, 2026) | The [Google Cloud Pub / Sub](https://cortex.marketplace.pan.dev/marketplace/details/GooglePubSub) content pack integrates with the Google Cloud Pub / Sub messaging service to enable you to send and receive messages between independent applications. It contains the following integration:

[/only]

[only CLOUD-RT]

For more information, see [Ingest logs and data from a GCP Pub/Sub](google-cloud-platform/ingest-logs-and-data-from-a-gcp-pub-sub.md).
|
| Link to full configuration Cloud Service Provider (CSP) onboarding data source instructions | [Onboard Google Cloud Platform](../../cloud-service-provider-csp-onboarding/google-cloud-platform-cloud-onboarding/onboard-google-cloud-platform.md) |
| Link to basic configuration Cloud Service Provider (CSP) onboarding data source instructions for Cortex XDR NG SIEM, Cortex XDR Enterprise license, and Cortex XDR Enterprise+ licenses. | [How to onboard Google Cloud Platform](../../cloud-service-provider-csp-onboarding/google-cloud-platform-cloud-onboarding/how-to-onboard-google-cloud-platform.md) |
| Links to content pack/ integration details (onboarded prior to July 26, 2026) | The [Google Cloud Pub / Sub](https://cortex.marketplace.pan.dev/marketplace/details/GooglePubSub) content pack integrates with the Google Cloud Pub / Sub messaging service to enable you to send and receive messages between independent applications. It contains the following integration:

[/only]

- [Google Cloud Pub/Sub](https://xsoar.pan.dev/docs/reference/integrations/google-pub-sub): Use this integration to enable automated security operations and issue response through a series of dedicated commands that manage messaging topics, subscriptions, and message flow. For example, there are commands for listing, creating, updating, and deleting topics and subscriptions, publishing messages, and manually pulling or seeking messages for processing.

[only XSIAM]

This integration requires specific elevated permissions such as Project-Owner or Pub/Sub Admin.
|
| Link to connector (onboarded after July 26, 2026) | [Google Cloud](google-cloud.md) |

[/only]

[only XDR CLOUD-RT]

This integration requires specific elevated permissions such as Project-Owner or Pub/Sub Admin.
|

[/only]
