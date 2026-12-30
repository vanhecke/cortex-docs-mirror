# Microsoft Defender for Endpoint Events

Path: Cortex XSIAM Documentation > Configure Cortex XSIAM > Cortex XSIAM Data Sources and Connectors > Vendor-specific data sources and connectors > Microsoft > Microsoft Defender for Endpoint Events
Source: https://cortex-docs.paloaltonetworks.com/cortex-xsiam/configure-cortex-xsiam/cortex-xsiam-data-sources/vendor-specific-data-sources-and-connectors/microsoft/microsoft-defender-for-endpoint-events
Products: cortex-xsiam
Summary: Use Microsoft Defender for Endpoint Events data with Cortex XSIAM.
You can configure collecting Microsoft Defender for Endpoints raw EDR event data using a Standard Collector or with a content pack integration (onboarded prior to July 26, 2026):

- Standard Collector overview: Forward raw EDR event data from Microsoft Defender for Endpoint Events, streamed to Azure Event Hubs to Cortex XSIAM using the Microsoft Defender for Endpoint Events data source.
- Link to Standard Collector instructions: [Ingest raw EDR events from Microsoft Defender for Endpoint](microsoft-defender-for-endpoint-events/ingest-raw-edr-events-from-microsoft-defender-for-endpoint.md)
- Links to content pack/ integration details (onboarded prior to July 26, 2026): [Microsoft Defender for Endpoint](https://xsoar.pan.dev/docs/reference/integrations/microsoft-defender-advanced-threat-protection): Use this integration to connect to the MDE platform and import events as Cortex XSIAM issues to facilitate investigation and remediation actions. It includes playbooks, an automation script, and commands that perform endpoint investigation and response, collect indicator and file statistics, and retrieve authentication and permission details. You can run the commands from the CLI, as part of an automation, or in a playbook. After you successfully execute a command, a DBot message appears in the War Room with the command details.
- Links to content pack/ integration details (onboarded prior to July 26, 2026): Microsoft Defender for Endpoint Alerts (deprecated): Use the Office 365 data source instead (Standard Collector).
