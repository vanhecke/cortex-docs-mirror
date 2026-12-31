# Workday
> Configure the Workday data source and connectors in Cortex XSIAM.
Applies to: XSIAM
Other versions: AGENTIX `../../../configure-cortex-agentix/cortex-agentix-data-sources-and-connectors/vendor-specific-data-sources-and-connectors/workday.md`; CLOUD-PM CLOUD-RT `../../../cortex-cloud-data-sources-and-connectors/vendor-specific-data-sources/workday.md`; CLOUD-PM CLOUD-RT `../../../cortex-cloud-data-sources-and-connectors/vendor-specific-data-sources/workday/workday.md`; XDR `../../../configure-cortex-xdr/cortex-xdr-data-sources/vendor-specific-data-sources/workday.md`; XSIAM `workday/workday.md`
src: cortex-xsiam/configure-cortex-xsiam/cortex-xsiam-data-sources/vendor-specific-data-sources-and-connectors/workday

You can configure collecting Workday report data using a standard collector, content pack integration (onboarded prior to July 26, 2026), or connector:

| Collection Method | Description |
|---|---|
| Standard collector overview | Forward Workday report data to Cortex XSIAM using the Workday data source. |
| Link to standard collector instructions | [Ingest report data from Workday](workday/ingest-report-data-from-workday.md) |
| Links to content pack/integration details (onboarded prior to July 26, 2026) | The [Workday](https://cortex.marketplace.pan.dev/marketplace/details/Workday) content pack provides solutions for financial management, human resources, and planning, specifically supporting the collection and modeling of user activity audit logs and sign-on events. It contains classifiers, modeling rules, and parsing rules, as well as the following integrations:

- [Workday Event Collector](https://xsoar.pan.dev/docs/reference/integrations/workday-event-collector): Use this integration containing the **`workday-get-activity-logging`** command to get activity logs from Workday. It requires the **`Workday Parsing Rule`** and **`Workday Modeling Rule`** for parsing and modeling ingested data.

- [Workday](https://xsoar.pan.dev/docs/reference/integrations/workday): Use this integration containing the **`workday-list-workers`** command to return information for specific workers.

- [Workday IAM](https://xsoar.pan.dev/docs/reference/integrations/workday-iam): Use this integration containing the **`workday-iam-get-full-report`** command to return report entries from Workday. It is part of the part of the IAM premium pack.

- [Workday Sign On Event Collector](https://xsoar.pan.dev/docs/reference/integrations/workday-sign-on-event-collector): Use this integration containing the **`workday-get-sign-on-events`** command to get sign-on logs from Workday. This command is used for developing/debugging and is to be used with caution, as it can create events, leading to events duplication and exceeding the API request limitation.

|
| Link to connector |

- [Workday Automation and Collection](workday/workday-automation-and-collection.md) (onboarded after July 26, 2026)

- [Workday](workday/workday.md)

|
