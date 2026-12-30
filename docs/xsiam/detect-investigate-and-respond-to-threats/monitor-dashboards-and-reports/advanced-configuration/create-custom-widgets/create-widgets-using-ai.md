# Create widgets using AI

Path: Cortex XSIAM Documentation > Detect, Investigate, and respond to threats > Monitor dashboards and reports > Advanced configuration > Create custom widgets > Create widgets using AI
Source: https://cortex-docs.paloaltonetworks.com/cortex-xsiam/detect-investigate-and-respond-to-threats/monitor-dashboards-and-reports/advanced-configuration/create-custom-widgets/create-widgets-using-ai
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-runtime-security/dashboards-and-reports/monitor-dashboards-and-reports/advanced-configuration/create-custom-widgets/create-widgets-using-ai
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-posture-management/dashboards-and-reports/monitor-dashboards-and-reports/advanced-configuration/create-custom-widgets/create-widgets-using-ai
Source: https://cortex-docs.paloaltonetworks.com/cortex-xdr/detect-investigate-and-respond-to-threats/monitor-dashboards-and-reports/advanced-configuration/create-custom-widgets/create-widgets-using-ai
Source: https://cortex-docs.paloaltonetworks.com/data-security-documentation/inventory-and-monitoring/dashboards-and-reports/advanced-configuration/create-custom-widgets/create-widgets-using-ai
Source: https://cortex-docs.paloaltonetworks.com/cortex-agentix/detect-investigate-and-respond-to-threats/monitor-dashboards-and-reports/advanced-configuration/create-custom-widgets/create-widgets-using-ai
Applies to: Cortex XSIAM, Cortex Cloud, Cortex XDR, Cortex Data Security, Cortex AgentiX
Products: cortex-xsiam
Summary: Use AI to create Cortex XSIAM dashboard widgets from natural language prompts.

Use natural language prompts to request visual insights by instructing the **Agentic Assistant** to display its findings as charts or graphs. This makes it easy to visualize data for threat hunting, business intelligence, or investigations without writing XQL queries or manually creating data visualization.

When you request a visualization, the agent generates an XQL query, executes it, and then presents the results in a graph. **Agentic Assistant** supports all graph types supported by the Cortex Platform.

Step 1

**From the Widget Library, select Create widget > Generate with AI.**

Step 2

**Input a natural language prompt describing the security metrics you want to evaluate.**

For example: _"Show me a bar chart of failed user logins sorted by country over the last week"_.

The **Agentic Assistant** parses your request and creates a widget visualization.

Step 3

**(Optional) Provide additional prompts to refine the widget using the Agentic Assistant.**

Step 4

**(Optional) Refine the widget manually in XQL.**

Click the three dots icon on the widget and **Edit in XQL** to open the query in **XQL Search**. You can edit the query or use the **Chart Editor** to change the visualization. See [Create XQL widgets](create-xql-widgets.md) for instructions.

Step 5

**Save to the Widget Library.**

Click the three dots icon on the widget and **Save as Widget**. You can define the widget name, description, and visibility level (Public or Restricted).

**Best practices for prompting**\
We recommend using clear specific language to request that the agent create these visualizations. Use terminology such as:

* Create a pie chart showing the distribution of issue severities over the last 7 days.
* Visualize the top 10 targeted assets by malware in a bar chart.
* Generate a line chart tracking the number of failed login attempts per day for the past month.
