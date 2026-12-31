# Use natural language to query and visualize your data
> Prompt Cortex Agentic Assistant agents to create graphs and charts from its findings in Cortex.
Applies to: XSIAM XDR CLOUD-PM CLOUD-RT AGENTIX
src: cortex-xsiam/detect-investigate-and-respond-to-threats/agentic-assistant-chat/use-natural-language-to-query-and-visualize-your-data, cortex-xdr/detect-investigate-and-respond-to-threats/agentic-assistant-chat/use-natural-language-to-query-and-visualize-your-data, cortex-cloud-posture-management/agentic-assistant/use-natural-language-to-query-and-visualize-your-data, cortex-cloud-runtime-security/agentic-assistant-chat/agentic-assistant-chat/use-natural-language-to-query-and-visualize-your-data, cortex-agentix/detect-investigate-and-respond-to-threats/agentic-assistant-chat/use-natural-language-to-query-and-visualize-your-data

[only XSIAM AGENTIX]

Use natural language prompts to request visual insights by instructing the Agentic Assistant to display its findings as charts or graphs. This makes it easy to visualize data for threat hunting, business intelligence, or investigations without writing XQL queries or manually creating data visualizations.

[/only]

[only XDR CLOUD-PM CLOUD-RT]

Use natural language prompts to request visual insights by instructing the Agentic Assistant to display its findings as charts or graphs. This makes it easy to visualize data for threat hunting, business intelligence, or investigations without writing XQL queries or manually creating data visualization.

[/only]

When you request a visualization, the agent generates an XQL query, executes it, and then presents the results in a graph. Agentic Assistant supports all graph types supported by the Cortex Platform.

[only XSIAM XDR CLOUD-PM CLOUD-RT]

This feature is provided as a built-in system hidden action and does not appear in the Agentic Assistant Hub. It is an enhancement of the built-in TextToXQL and Cortex - Run XQL Query actions. For more information, see [Create and run XQL queries with Agentic Assistant chat](create-and-run-xql-queries-with-agentic-assistant-chat.md).

**Best practices for prompting**

[/only]

[only AGENTIX]

This feature is provided as a built-in system hidden action and does not appear in the Agents Hub. It is an enhancement of the built-in TextToXQL and Cortex - Run XQL Query actions. For more information, see [Create and run XQL queries with Agentic Assistant chat](create-and-run-xql-queries-with-agentic-assistant-chat.md).

### Prompt the Agentic Assistant for charts and graphs

[/only]

[only XSIAM AGENTIX]

We recommend using clear, specific language to request that the agent create these visualizations. Use terminology such as:

[/only]

[only XDR CLOUD-PM CLOUD-RT]

We recommend using clear specific language to request that the agent create these visualizations. Use terminology such as:

[/only]

[only XSIAM XDR CLOUD-PM CLOUD-RT]

* Create a pie chart showing the distribution of alert severities over the last 7 days.
* Visualize the top 10 targeted assets by malware in a bar chart.
* Generate a line chart tracking the number of failed login attempts per day for the past month.

**Visualization capabilities**

[/only]

[only AGENTIX]

* Create a pie chart showing the distribution of alert severities over the last 7 days.
* Visualize the top 10 targeted assets by malware in a bar chart.
* Generate a line chart tracking several failed login attempts per day for the past month.

### Agentic Assistant visualization capabilities

[/only]

[only XSIAM AGENTIX]

To help you get the most out of your generated graphs and charts, the Agentic Assistant supports the following capabilities:

[/only]

[only XDR CLOUD-PM CLOUD-RT]

To help you get the most out of your generated grpahs and charts, the Agentic Assistant supports the following capabilities:

[/only]

* **Visualization creation or editing**: You can use natural language to instruct the agent to build a new query from scratch or to modify an existing one.
* **Data filtering**: You can ask the agent to alter the visual representation of your data. The system supports filtering without risking any changes to or breaking the existing underlying XQL query.
*   **Dashboard integration**: Once the graph or chart is created, you can click [icon: three dots dark] to save it to the **Widget Library** and then apply it to your dashboard from the **Widget Library**.

### Note
Once the graph or chart is saved to the **Widget Library**, the link to the chat artifact is severed, and the agent does not track subsequent changes made to the widget or the dashboard.
