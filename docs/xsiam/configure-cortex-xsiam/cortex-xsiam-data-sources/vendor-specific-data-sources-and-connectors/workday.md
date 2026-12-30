# Workday

Path: Cortex XSIAM Documentation > Configure Cortex XSIAM > Cortex XSIAM Data Sources and Connectors > Vendor-specific data sources and connectors > Workday
Source: https://cortex-docs.paloaltonetworks.com/cortex-xsiam/configure-cortex-xsiam/cortex-xsiam-data-sources/vendor-specific-data-sources-and-connectors/workday
Products: cortex-xsiam
Summary: Configure the Workday data source and connectors in Cortex XSIAM.
You can configure collecting Workday report data using a standard collector, content pack integration (onboarded prior to July 26, 2026), or connector:

- Standard collector overview: Forward Workday report data to Cortex XSIAM using the Workday data source.
- Link to standard collector instructions: [Ingest report data from Workday](workday/ingest-report-data-from-workday.md)
- Links to content pack/integration details (onboarded prior to July 26, 2026): [Workday Event Collector](https://xsoar.pan.dev/docs/reference/integrations/workday-event-collector): Use this integration containing the **workday-get-activity-logging** command to get activity logs from Workday. It requires the **Workday Parsing Rule** and **Workday Modeling Rule** for parsing and modeling ingested data.
- Links to content pack/integration details (onboarded prior to July 26, 2026): [Workday](https://xsoar.pan.dev/docs/reference/integrations/workday): Use this integration containing the **workday-list-workers** command to return information for specific workers.
- Links to content pack/integration details (onboarded prior to July 26, 2026): [Workday IAM](https://xsoar.pan.dev/docs/reference/integrations/workday-iam): Use this integration containing the **workday-iam-get-full-report** command to return report entries from Workday. It is part of the part of the IAM premium pack.
- Links to content pack/integration details (onboarded prior to July 26, 2026): [Workday Sign On Event Collector](https://xsoar.pan.dev/docs/reference/integrations/workday-sign-on-event-collector): Use this integration containing the **workday-get-sign-on-events** command to get sign-on logs from Workday. This command is used for developing/debugging and is to be used with caution, as it can create events, leading to events duplication and exceeding the API request limitation.
- Link to connector: [Workday Automation and Collection](workday/workday-automation-and-collection.md) (onboarded after July 26, 2026)
- Link to connector: [Workday](workday/workday.md)
