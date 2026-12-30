# Ingest logs and data from Google Workspace

Path: Cortex XSIAM Documentation > Configure Cortex XSIAM > Cortex XSIAM Data Sources and Connectors > Vendor-specific data sources and connectors > Google > Google Workspace > Ingest logs and data from Google Workspace
Source: https://cortex-docs.paloaltonetworks.com/cortex-xsiam/configure-cortex-xsiam/cortex-xsiam-data-sources/vendor-specific-data-sources-and-connectors/google/google-workspace/ingest-logs-and-data-from-google-workspace
Products: cortex-xsiam
Summary: Collect Google Workspace data with Cortex XSIAM.
Cortex XSIAM can ingest various types of data from Google Workspace. Most data is collected as audit events from various Google reports using the Google Workspace data collector.

To receive logs from Google Workspace for any of the data types except emails, you must first enable the Google Workspace Admin SDK API with a user with access to the Admin SDK Reports API. For emails, you must set up a compliance email account as explained in the prerequisite steps below and then enable the Google Workspace Gmail API.

Once implemented, you can then configure the Data Sources & Integrations settings in Cortex XSIAM. After you set up data collection, Cortex XSIAM begins receiving new logs and data from the source.


## Parts

- [Part 2](ingest-logs-and-data-from-google-workspace--02-ingestible-data-types.md)
- [Part 3](ingest-logs-and-data-from-google-workspace--03-set-up-the-google-workspace-integration.md)
- [Part 4](ingest-logs-and-data-from-google-workspace--04-data-visualization-and-analysis.md)
