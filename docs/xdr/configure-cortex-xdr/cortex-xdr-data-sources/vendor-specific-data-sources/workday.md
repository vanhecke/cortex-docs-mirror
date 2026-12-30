# Workday

Path: Cortex XDR Documentation > Configure Cortex XDR > Cortex XDR Data Sources and Connectors > Vendor-specific data sources and connectors > Workday
Source: https://cortex-docs.paloaltonetworks.com/cortex-xdr/configure-cortex-xdr/cortex-xdr-data-sources/vendor-specific-data-sources/workday
Products: cortex-xdr
Summary: Configure Workday data sources for Cortex XDR.
Here are the articles in this section:

* ingest-report-data-from-workday

You can configure collecting Workday report data using a standard collector or content pack integration (onboarded prior to July 26, 2026):

- Standard collector overview: Forward Workday report data to Cortex XDR using the Workday data source.
- Link to standard collector instructions: [Ingest report data from Workday](workday/ingest-report-data-from-workday.md)
- Links to content pack/integration details (onboarded prior to July 26, 2026): [Workday Event Collector](https://xsoar.pan.dev/docs/reference/integrations/workday-event-collector): Use this integration containing the **workday-get-activity-logging** command to get activity logs from Workday. It requires the **Workday Parsing Rule** and **Workday Modeling Rule** for parsing and modeling ingested data.
- Links to content pack/integration details (onboarded prior to July 26, 2026): [Workday](https://xsoar.pan.dev/docs/reference/integrations/workday): Use this integration containing the **workday-list-workers** command to return information for specific workers.
- Links to content pack/integration details (onboarded prior to July 26, 2026): [Workday IAM](https://xsoar.pan.dev/docs/reference/integrations/workday-iam): Use this integration containing the **workday-iam-get-full-report** command to return report entries from Workday. It is part of the part of the IAM premium pack.
- Links to content pack/integration details (onboarded prior to July 26, 2026): [Workday Sign On Event Collector](https://xsoar.pan.dev/docs/reference/integrations/workday-sign-on-event-collector): Use this integration containing the **workday-get-sign-on-events** command to get sign-on logs from Workday. This command is used for developing/debugging and is to be used with caution, as it can create events, leading to events duplication and exceeding the API request limitation.
