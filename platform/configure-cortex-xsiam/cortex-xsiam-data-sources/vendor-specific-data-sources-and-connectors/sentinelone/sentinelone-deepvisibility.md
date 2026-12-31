# SentinelOne DeepVisibility
> Configure SentinelOne DeepVisibility data ingestion for Cortex XSIAM.
Applies to: XSIAM
src: cortex-xsiam/configure-cortex-xsiam/cortex-xsiam-data-sources/vendor-specific-data-sources-and-connectors/sentinelone/sentinelone-deepvisibility

You can configure collecting SentinelOne DeepVisibility raw EDR event data using a Standard Collector, content pack integration (onboarded prior to July 26, 2026), or connector (onboarded after July 26, 2026):

| Collection Method | Description |
|---|---|
| Standard Collector overview | Forward raw EDR event data from SentinelOne DeepVisibility to Cortex XSIAM, streamed via Cloud Funnel to Amazon S3 using the SentinelOne - Deep Visibility data source. |
| Link to Standard Collector instructions | [Ingest raw EDR events from SentinelOne DeepVisibility](sentinelone-deepvisibility/ingest-raw-edr-events-from-sentinelone-deepvisibility.md) |
| Links to content pack/integration instructions (onboarded prior to July 26, 2026) | The [SentinelOne](https://cortex.marketplace.pan.dev/marketplace/details/SentinelOne) content pack provides capabilities for endpoint protection, allowing users to receive alerts, manage protection policies, search processes, and execute remediation actions on endpoints. The SentinelOne pack contains classifiers, issue fields, issue types, layouts, modeling rules, and playbooks. It also includes the following integrations:

- [SentinelOne Activity and Alerts](https://xsoar.pan.dev/docs/reference/integrations/sentinel-one-event-collector): Use this integration to fetch activities, threats, and issues from SentinelOne using the **`sentinelone-get-events`** command.

- [SentinelOne v2 (Partner Contribution)](https://xsoar.pan.dev/docs/reference/integrations/sentinel-one-v2): Use this integration to send requests to your management server and get responses with data pulled from agents or from the management database. It includes commands to connect, disconnect, shut down, and uninstall agents as well as get agent, threat, and site information.

|
| Link to connector (onboarded after July 26, 2026) | [SentinelOne](sentinelone.md) |
