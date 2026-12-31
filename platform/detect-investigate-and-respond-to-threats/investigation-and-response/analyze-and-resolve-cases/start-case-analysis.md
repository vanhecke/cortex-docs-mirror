# Start case analysis
> Start Cortex case analysis from the Cases page, a unified workspace for investigation and response.
Applies to: XSIAM XDR CLOUD-PM CLOUD-RT AGENTIX
src: cortex-xsiam/detect-investigate-and-respond-to-threats/investigation-and-response/analyze-and-resolve-cases/start-case-analysis, cortex-xdr/detect-investigate-and-respond-to-threats/investigate-and-respond-to-cases/analyze-and-resolve-cases/start-case-analysis, cortex-cloud-posture-management/cases-and-issues/analyze-and-resolve-cases/start-case-analysis, cortex-cloud-runtime-security/cases-and-issues/analyze-and-resolve-cases/start-case-analysis, cortex-agentix/detect-investigate-and-respond-to-threats/investigation-and-response/analyze-and-resolve-cases/start-case-analysis

[only XSIAM XDR CLOUD-PM AGENTIX]

**Note:**
This section describes the product in **default mode** and using the **Split** view. If you are using **legacy mode**, see [Detailed View](analyze-case-details/detailed-view~xsiam.md).

[/only]

[only CLOUD-RT]

**Note:**
This section describes the product in **default mode** and using the **Split** view. If you are using **legacy mode**, see [Detailed view](analyze-case-details/detailed-view~xsiam.md).

[/only]

To start analyzing a case, open the case from the main **Cases** page. In the Split view, click a case to open it in the side panel. To open a case in a full page layout, right-click a case in the list and select **View case in new tab**.

The case card opens a dedicated workspace where you can fully understand, investigate, and resolve the case from start to finish.

The case card brings together case context, correlated issues, affected assets, and remediation actions in one place. It helps you quickly understand the case context, see how events are connected, and take action with confidence. Click through the view to dive into investigation data, resolution tasks, and AI assistance without switching pages or losing context, keeping your focus on resolution.

### **Case analysis and resolution process**

### **Core components**

The following table describes the core components of case analysis and resolution:

[only XSIAM XDR CLOUD-PM CLOUD-RT]

| Component | Description | Link to detailed information |
|---|---|---|
| Agentic Assistant | Provides side-by-side support by recognizing case context, delivering advanced summarization, and helping you pivot to additional investigative views. | [Agentic Assistant- Case Investigation agent](start-case-analysis/agentic-assistant-case-investigation-agent.md) |
| AI-generated case title and description | Helps you quickly understand the scope and nature of the case by summarizing key case details. | [AI-generated case summaries](establish-case-context/ai-generated-case-summaries.md) |
| Case overview | Breaks down case components to help you understand how the case was built:

[/only]

[only AGENTIX]

| Component | Description | Link to detailed information |
|---|---|---|
| Agentic Assistant | Provides side-by-side support by recognizing case context, delivering advanced summarization, and helping you pivot to additional investigative views. | [Agentic Assistant — Case Investigation agent](start-case-analysis/agentic-assistant-case-investigation-agent.md) |
| AI-generated case title and description | Helps you quickly understand the scope and nature of the case by summarizing key case details. | [AI-generated case summaries](establish-case-context.md) |
| Case overview | Breaks down case components to help you understand how the case was built:

[/only]

- **Grouping graph:** Illustrates issue relationships

- **Evidence:** Details casualties and events

- **Issue feed:** Narrates the case story

- **Associated assets, artifacts, and MITRE ATT&#x26;CK tactics**: Provides additional context and links to detailed views and actions

[only XSIAM XDR CLOUD-PM AGENTIX]

| [Analyze case details](analyze-case-details.md) |
| Case timeline | Provides a chronological record of security events and analyst actions to streamline investigations and evidence management. | [Case timeline](analyze-case-details/case-timeline.md) |
| Detailed view | Provides detailed information about the investigation in a tabular format, for example Timeline and War Room. | [Detailed View](analyze-case-details/detailed-view~xsiam.md) |
| Resolution Center | Guides you towards resolution by presenting actionable remediation steps and enables you to track all related playbook tasks without opening individual playbooks. | [Resolution Center](resolve-the-case/resolution-center.md) |

[/only]

[only XDR]

### **Agentic Assistant- Case Investigation agent**

The **Agentic Assistant** is a context-aware, generative intelligence tool embedded directly within the case card. It is designed to act as a side-by-side partner for security analysts, eliminating the need to pivot away from the investigation to consolidate complex data.

When you open the Agentic Assistant you can select the agent that is best suited for each task. The dedicated Case Investigation agent can help you with your case investigation. It specializes in advanced summarization, and recognizes the context of the case, ensuring every insight provided is highly relevant and grounded in the specific issues, assets, and telemetry of the current investigation.

For more information about using other agents in the Agentic Assistant, see [Get started with Agentic Assistant chat](../../agentic-assistant-chat/get-started-with-agentic-assistant-chat.md).

Core functionalities of the Case Investigation agent

To streamline case analysis, the assistant provides the following areas of support:

* Dynamic summarization of log data and issues into clear, actionable narratives, including:
  * **Executive overviews:** High-level summaries that focus on impact and risk.
  * **Extended technical overviews:** Deep-dive summaries that outline the technical progression of the threat.
* Focused contextual inquiries to extract specific details without manual filtering. You can ask targeted questions regarding:
  * **Issue deep-dives:** Understanding the specific triggers and severity of an issue.
  * **Asset relationships:** Identifying which users or devices are at the center of the activity.
  * **Asset and artifact investigation:** Understanding the impact and risk of the assets and artifacts in the investigation.
* Intelligent pivoting and clarification to help you navigate through complex investigations:
  * **Entity-specific prompts:** By clicking **Ask AI** next to a specific entity (such as an IP address or file hash), the assistant launches with a pre-configured prompt tailored to that specific object.
  * **Investigation guidance:** It suggests potential next steps and actions, and links to detailed views

[/only]

[only CLOUD-RT]

| [Analyze case details](analyze-case-details.md) |
| Case timeline | Provides a chronological record of security events and analyst actions to streamline investigations and evidence management. | [Case timeline](analyze-case-details/case-timeline.md) |
| Detailed view | Provides detailed information about the investigation in a tabular format, for example Timeline and War Room. | [Detailed view](analyze-case-details/detailed-view~xsiam.md) |
| Resolution Center | Guides you towards resolution by presenting actionable remediation steps and enables you to track all related playbook tasks without opening individual playbooks. | [Resolution Center](resolve-the-case/resolution-center.md) |

[/only]
