# Data Inventory

Path: Cortex XSIAM Documentation > Detect, Investigate, and respond to threats > Monitor dashboards and reports > Dashboard reference > Command Center reference > XSIAM Command Center > Data Inventory
Source: https://cortex-docs.paloaltonetworks.com/cortex-xsiam/detect-investigate-and-respond-to-threats/monitor-dashboards-and-reports/dashboard-reference/command-center-reference/xsiam-command-center/data-inventory
Products: cortex-xsiam
Summary: Use Cortex XSIAM Data Inventory to monitor data sources, coverage, and security telemetry.
The **Data Inventory** provides a dynamic view of the data sources that are ingesting data into Cortex XSIAM. You can see breakdowns of data ingestion by data source, ingestion rates, trends, and prevented events.

You can access the dashboard from the **XSIAM Command Center** by clicking a data source, the number of **Endpoints** or **VM Brokers/XDRCs**. The **Data Inventory** includes incoming data sources and key performance indicators. The following table describes each of these sections:

- Data sources: Connected endpoints
- Data sources: PANW integrations
- Data sources: 3rd party data sources Only registered Cortex XSIAM data sources are displayed in this view. To register a data source, install the relevant integration in the Marketplace.
- Key performance indicators: **Event Ingestion** and **Data Ingestion** display the amount of data and events ingested during the time frame and the ingestion rate. The trend percentages for the key performance indicators are calculated by comparing the totals from the current time frame with the totals of the previous time frame. An arrow indicates whether the rates are rising or falling in comparison to the previous time frame's total.
- Key performance indicators: **Collection errors** displays the number of collection errors that occurred in the time frame. Collection errors occur when integration instances that fetch data have an error status.
