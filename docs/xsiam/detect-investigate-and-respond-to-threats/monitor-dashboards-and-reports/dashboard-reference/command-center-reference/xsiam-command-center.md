# XSIAM Command Center

Path: Cortex XSIAM Documentation > Detect, Investigate, and respond to threats > Monitor dashboards and reports > Dashboard reference > Command Center reference > XSIAM Command Center
Source: https://cortex-docs.paloaltonetworks.com/cortex-xsiam/detect-investigate-and-respond-to-threats/monitor-dashboards-and-reports/dashboard-reference/command-center-reference/xsiam-command-center
Products: cortex-xsiam
Summary: Use the XSIAM Command Center to monitor Cortex XSIAM security operations and key metrics.
The **XSIAM Command Center** dashboard provides a dynamic overview of your security operations processes, and supports drilldowns to additional dashboards and dedicated pages. The dashboard gives a visualization of the current status of your tenant and its activity during the selected time frame. Click on any element to drill down to dashboards or pages displaying data that is filtered by your selection.

In addition, click on **Cortex Agentic Assistant** to open a dashboard detailing how Cortex XSIAM uses AI Agentic technology in your environment. For more information, see [Cortex Agentic Assistant](cortex-agentic-assistant-dashboard.md).

[image: XSIAM_Command_Center-Platform.png]

The **XSIAM Command Center** includes incoming data, cases, and issues, and key performance indicators. The following table describes each of these sections:

- Incoming data: Number of connected Cortex XDR agent endpoints providing EDR data.
- Incoming data: Data source instances grouped by integration and ordered by ingestion volume. Integrations shown in red indicate there is currently an error.
- Cases and issues: The number of issues opened during the time frame.
- Cases and issues: The number of cases that were created in response to the issues. Cases are split into manual cases and automated cases, where automated cases contain at least one playbook. You can also see the number of resolved cases and open cases broken down by severity.
- Key performance indicators: The amount of data and events ingested during the time frame and the ingestion rate.
- Key performance indicators: The number of currently open cases broken down by severity. This number represents all open cases on the system, and is not time frame specific.
- Key performance indicators: The number of attacks prevented by Cortex XSIAM during the time frame.

From the **XSIAM Command Center**, you can drill down to the following dashboards:

* [Cortex Agentic Assistant dashboard](cortex-agentic-assistant-dashboard.md)
* [Data Inventory](xsiam-command-center/data-inventory.md)
* [Dynamic View](xsiam-command-center/dynamic-view.md)
* [Cases Overview](xsiam-command-center/cases-overview.md)
