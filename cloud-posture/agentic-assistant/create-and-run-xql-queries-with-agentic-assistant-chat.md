---
description: >-
  Use natural language in Cortex Agentic Assistant Chat to automatically
  generate and execute Cortex Query Language (XQL) queries in Cortex Cloud.
tags:
  - cortex-cloud-posture
  - cortex-cloud
---

# Create and run XQL queries with Agentic Assistant chat

With the Agentic Assistant Chat, security analysts can query system datasets without writing manual XQL code. By typing plain English prompts, the assistant translates your intent into valid XQL, executes the search, and previews the results directly in your chat interface.

### Core capabilities and actions

The Cortex Agentic Assistant relies on the following actions to handle XQL requests:

| Action                   | Description                                                                                                                                                                                                                                                      |
| ------------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `TextToXQL`              | <p>Translates natural language prompts into valid XQL syntax.</p><div data-gb-custom-block data-tag="hint" data-style="info" class="hint hint-info"><p>This is a hidden system action and cannot be removed or displayed in the Agentic Assistant Hub.</p></div> |
| `Cortex - Run XQL Query` | Executes an XQL query against your datasets and returns the results.                                                                                                                                                                                             |

{% hint style="info" %}
System agents include `Cortex - Run XQL Query` by default. If you are using a custom agent, ensure the `Cortex - Run XQL Query` action is enabled; otherwise, the agent cannot run queries.
{% endhint %}

### **Data access and permission requirements**

* System datasets only: The `TextToXQL` action supports system datasets, but cannot create XQL queries for custom datasets. You can manually write a query for custom datasets and ask the agent to run the query.
* Role-Based Access Control (RBAC): The `TextToXQL` action can generate XQL queries for datasets that you do not have permission to access, but the Cortex - Run XQL Query action can only execute if you have the necessary permissions for the dataset.

### How to create and run XQL Queries

{% stepper %}
{% step %}
**Open Cortex Agentic Assistant Chat**

Navigate to the Agentic Assistant Chat panel.
{% endstep %}

{% step %}
**Prompt the Assistant**

Prompt the assistant using clear, intent-driven natural language.

Recommended prompt phrases

* _"Create an XQL query to..."_
* _"Build an XQL query for..."_
* _"Generate an XQL query that..."_

Example prompts:

* _"Build an XQL query to search for all failed login attempts in the past 24 hours."_
* "Generate an XQL query that filters for high-severity process execution events on host `Workstation-01`."
{% endstep %}

{% step %}
**Review and run**

1. Automatic or Manual Execution: The agent displays the generated XQL query. Depending on your instructions, it will execute automatically or wait for manual confirmation.
2. Inspect Results: View result previews directly inside the chat window.
3. Pivot to Detailed Search: Click the query link to pivot directly to the XQL Search page to analyze full dataset outputs, modify stages, or save the query.
{% endstep %}
{% endstepper %}

{% hint style="info" %}
Running XQL queries manually through an agent does not consume compute units. This includes scenarios where you prompt the agent to create and execute a multi-step plan.
{% endhint %}
