# Create and run XQL queries with Agentic Assistant chat
> Use natural language in Cortex Agentic Assistant Chat to automatically generate and execute Cortex Query Language (XQL) queries in Cortex.
Applies to: XSIAM XDR CLOUD-PM CLOUD-RT AGENTIX
src: cortex-xsiam/detect-investigate-and-respond-to-threats/agentic-assistant-chat/create-and-run-xql-queries-with-agentic-assistant-chat, cortex-xdr/detect-investigate-and-respond-to-threats/agentic-assistant-chat/create-and-run-xql-queries-with-agentic-assistant-chat, cortex-cloud-posture-management/agentic-assistant/create-and-run-xql-queries-with-agentic-assistant-chat, cortex-cloud-runtime-security/agentic-assistant-chat/agentic-assistant-chat/create-and-run-xql-queries-with-agentic-assistant-chat, cortex-agentix/detect-investigate-and-respond-to-threats/agentic-assistant-chat/create-and-run-xql-queries-with-agentic-assistant-chat

With the Agentic Assistant Chat, security analysts can query system datasets without writing manual XQL code. By typing plain English prompts, the assistant translates your intent into valid XQL, executes the search, and previews the results directly in your chat interface.

### Core capabilities and actions

[only XSIAM CLOUD-PM CLOUD-RT AGENTIX]

The Cortex Agentic Assistant relies on the following actions to handle XQL requests:

[/only]

[only XSIAM CLOUD-PM CLOUD-RT]

| Action | Description |
|---|---|
| `TextToXQL` | Translates natural language prompts into valid XQL syntax.
This is a hidden system action and cannot be removed or displayed in the Agentic Assistant Hub.
|
| `Cortex - Run XQL Query` | Executes an XQL query against your datasets and returns the results. |

[/only]

[only XDR]

| Action | Description |
|---|---|
| `TextToXQL` | Translates natural-language prompts into valid XQL syntax. This hidden system action cannot be removed or displayed in Agentic Assistant Hub. |
| `Cortex - Run XQL Query` | Runs an XQL query against your datasets and returns results. |

[/only]

[only AGENTIX]

| Action | Description |
|---|---|
| `TextToXQL` | Translates your natural language request into a valid XQL query. This is a hidden system action and cannot be removed or displayed in the Agentic Assistant Hub. |
| `Cortex - Run XQL Query` | Executes an XQL query against your datasets and returns the results. |

[/only]

**Note:**
System agents include `Cortex - Run XQL Query` by default. If you are using a custom agent, ensure the `Cortex - Run XQL Query` action is enabled; otherwise, the agent cannot run queries.

### **Data access and permission requirements**

* System datasets only: The `TextToXQL` action supports system datasets, but cannot create XQL queries for custom datasets. You can manually write a query for custom datasets and ask the agent to run the query.
* Role-Based Access Control (RBAC): The `TextToXQL` action can generate XQL queries for datasets that you do not have permission to access, but the Cortex - Run XQL Query action can only execute if you have the necessary permissions for the dataset.

### How to create and run XQL Queries

#### Open Cortex Agentic Assistant Chat

Navigate to the Agentic Assistant Chat panel.

#### Prompt the Assistant

Prompt the assistant using clear, intent-driven natural language.

[only XSIAM CLOUD-PM CLOUD-RT]

Recommended prompt phrases

[/only]

[only AGENTIX]

Use phrases such as:

[/only]

[only XSIAM CLOUD-PM CLOUD-RT AGENTIX]

* _"Create an XQL query to..."_
* _"Build an XQL query for..."_
* _"Generate an XQL query that..."_

[/only]

[only XSIAM CLOUD-PM CLOUD-RT]

Example prompts:

* _"Build an XQL query to search for all failed login attempts in the past 24 hours."_
* "Generate an XQL query that filters for high-severity process execution events on host `Workstation-01`."

[/only]

[only XDR]

Recommended prompts:

* _“Create an XQL query to…”_
* _“Build an XQL query for…”_
* _“Generate an XQL query that…”_

[/only]

[only XDR AGENTIX]

For example:

[/only]

[only XDR]

* “_Build an XQL query to find failed login attempts from the past 24 hours.”_
* _“Generate an XQL query for high-severity process executions on `Workstation-01`.”_

[/only]

[only AGENTIX]

* _"Build an XQL query to search for all failed login attempts in the past 24 hours."_
* "Generate an XQL query that filters for high-severity process execution events on host `Workstation-01`."

[/only]

#### Review and run

1. Automatic or Manual Execution: The agent displays the generated XQL query. Depending on your instructions, it will execute automatically or wait for manual confirmation.
2. Inspect Results: View result previews directly inside the chat window.
3. Pivot to Detailed Search: Click the query link to pivot directly to the XQL Search page to analyze full dataset outputs, modify stages, or save the query.

[only XSIAM CLOUD-PM CLOUD-RT AGENTIX]

**Note:**
Running XQL queries manually through an agent does not consume compute units. This includes scenarios where you prompt the agent to create and execute a multi-step plan.

[/only]

[only XDR]

**Note:**
Running XQL queries manually through an agent does not consume compute units. This includes multi-step plans that create and run queries.

[/only]
