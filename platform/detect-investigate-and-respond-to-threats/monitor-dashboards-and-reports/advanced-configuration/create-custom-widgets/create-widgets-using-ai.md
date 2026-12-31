# Create widgets using AI
> Use AI to create Cortex dashboard widgets from natural language prompts.
Applies to: XSIAM XDR CLOUD-PM CLOUD-RT DSPM AGENTIX
src: cortex-xsiam/detect-investigate-and-respond-to-threats/monitor-dashboards-and-reports/advanced-configuration/create-custom-widgets/create-widgets-using-ai, cortex-xdr/detect-investigate-and-respond-to-threats/monitor-dashboards-and-reports/advanced-configuration/create-custom-widgets/create-widgets-using-ai, cortex-cloud-posture-management/dashboards-and-reports/monitor-dashboards-and-reports/advanced-configuration/create-custom-widgets/create-widgets-using-ai, cortex-cloud-runtime-security/dashboards-and-reports/monitor-dashboards-and-reports/advanced-configuration/create-custom-widgets/create-widgets-using-ai, data-security-documentation/inventory-and-monitoring/dashboards-and-reports/advanced-configuration/create-custom-widgets/create-widgets-using-ai, cortex-agentix/detect-investigate-and-respond-to-threats/monitor-dashboards-and-reports/advanced-configuration/create-custom-widgets/create-widgets-using-ai

Use natural language prompts to request visual insights by instructing the **Agentic Assistant** to display its findings as charts or graphs. This makes it easy to visualize data for threat hunting, business intelligence, or investigations without writing XQL queries or manually creating data visualization.

When you request a visualization, the agent generates an XQL query, executes it, and then presents the results in a graph. **Agentic Assistant** supports all graph types supported by the Cortex Platform.

**From the Widget Library, select Create widget > Generate with AI.**

**Input a natural language prompt describing the security metrics you want to evaluate.**

For example: _"Show me a bar chart of failed user logins sorted by country over the last week"_.

The **Agentic Assistant** parses your request and creates a widget visualization.

**(Optional) Provide additional prompts to refine the widget using the Agentic Assistant.**

**(Optional) Refine the widget manually in XQL.**

Click the three dots icon on the widget and **Edit in XQL** to open the query in **XQL Search**. You can edit the query or use the **Chart Editor** to change the visualization. See [Create XQL widgets](create-xql-widgets.md) for instructions.

**Save to the Widget Library.**

Click the three dots icon on the widget and **Save as Widget**. You can define the widget name, description, and visibility level (Public or Restricted).

**Best practices for prompting**\
We recommend using clear specific language to request that the agent create these visualizations. Use terminology such as:

* Create a pie chart showing the distribution of issue severities over the last 7 days.
* Visualize the top 10 targeted assets by malware in a bar chart.
* Generate a line chart tracking the number of failed login attempts per day for the past month.
