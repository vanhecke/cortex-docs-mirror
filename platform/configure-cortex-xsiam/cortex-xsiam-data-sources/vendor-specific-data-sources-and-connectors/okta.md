# Okta
> Configure the Okta data source and connectors for Cortex.
Applies to: XSIAM CLOUD-PM
Other versions: DSPM AGENTIX `../../../cortex-data-security-data-sources-and-connectors/vendor-specific-data-sources-and-connectors/okta.md`; XDR CLOUD-RT `../../../configure-cortex-xdr/cortex-xdr-data-sources/vendor-specific-data-sources/okta.md`
src: cortex-xsiam/configure-cortex-xsiam/cortex-xsiam-data-sources/vendor-specific-data-sources-and-connectors/okta, cortex-cloud-posture-management/cortex-cloud-data-sources-and-connectors/vendor-specific-data-sources/okta

You can configure collecting Okta logs and data using a Standard Collector, content pack integration (onboarded prior to July 26, 2026), or connectors:

[only XSIAM]

| Collection Method | Description |
|---|---|
| Standard Collector overview | Forward logs and data to Cortex XSIAM from Okta using the Okta data source.

### **Important**
This collection method is now labeled as **Okta (Deprecated)** in the tenant, but is in the deprecating soon phase. While you can still create and use instances of this collector, we strongly recommend using the [Okta connector](okta/okta-connector.md)for all new instances to ensure long-term support and access to modern authentication methods.
|
| Link to Standard Collector instructions | The following types of logs can be ingested from Okta:

- Activity logs

For more information, see [Ingest logs and data from Okta](okta/ingest-logs-and-data-from-okta.md).
|
| Link to content pack/integration details (onboarded prior to July 26, 2026) | The [Okta](https://cortex.marketplace.pan.dev/marketplace/details/Okta/) content pack integrates with Okta's cloud-based identity management service to provide identity-centric visibility, enrichment, and automated response capabilities against threats. It contains automations, classifiers, modeling rules, parsing rules, playbooks, and scripts. It also includes the following integrations:

[/only]

[only CLOUD-PM]

| Okta vendor | Description |
|---|---|
| Standard Collector overview | Forward logs and data to Cortex Cloud from Okta using the Okta data source.

### **Important**
This collection method is now labeled as **Okta (Deprecated)** in the tenant, but is in the deprecating soon phase. While you can still create and use instances of this collector, we strongly recommend using the [Okta connector](okta/okta-connector.md)for all new instances to ensure long-term support and access to modern authentication methods.
|
| Link to Standard Collector instructions | The following types of logs can be ingested from Okta: Activity logs
For more information, see Ingest logs and data from Okta.
|
| Link to content pack/integration details (onboarded prior to July 26, 2026) | The [Okta](https://cortex.marketplace.pan.dev/marketplace/details/Okta/) content pack integrates with Okta's cloud-based identity management service to provide identity-centric visibility, enrichment, and automated response capabilities against threats. It contains automations, classifiers, modeling rules, parsing rules, playbooks, and scripts. It also includes the following integrations:

[/only]

- [Okta IAM](https://xsoar.pan.dev/docs/reference/integrations/okta-iam): Use this integration to interact with Okta's Identity Access Management service for executing CRUD operations related to employee lifecycle processes. It supports commands for selected features, such as those related to the Preference Center.

- [Okta v2](https://xsoar.pan.dev/docs/reference/integrations/okta-v2): Use this integration to integrate with Okta's cloud-based identity management service. It includes commands such as **`okta-expire-password`**, which can optionally revoke existing sessions and require a password change at next login, and supports updating network zones and getting user information by email.

- [Okta Event Collector](https://xsoar.pan.dev/docs/reference/integrations/okta-event-collector): Use this integration to collect event logs for authentication and Audit provided by the Okta admin API. It supports fetching events and includes commands related to date parsing.

|
| Link to connectors |

- [Okta Automation and Collection](okta/okta-automation-and-collection.md) (onboarded after July 26, 2026)

- [Okta connector](okta/okta-connector.md)

|
