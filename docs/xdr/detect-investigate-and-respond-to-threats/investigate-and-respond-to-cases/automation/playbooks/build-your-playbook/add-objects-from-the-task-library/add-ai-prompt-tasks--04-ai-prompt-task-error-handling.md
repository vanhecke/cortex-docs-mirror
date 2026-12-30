# Add AI Prompt tasks

Path: Cortex XDR Documentation > Detect, investigate, and respond to threats > Investigate and respond to cases > Automation > Playbooks > Build your playbook > Add objects from the Task Library > Add AI Prompt tasks
Source: https://cortex-docs.paloaltonetworks.com/cortex-xdr/detect-investigate-and-respond-to-threats/investigate-and-respond-to-cases/automation/playbooks/build-your-playbook/add-objects-from-the-task-library/add-ai-prompt-tasks
Products: cortex-xdr
Summary: Add AI Prompt tasks to a playbook.
Part: 4 of 4
* **Lists**: “Provide a bulleted list of...” or “Give me 5 key points.”
* **Tables**: “Create a table with columns for \[X], \[Y], and \[Z].”
* **Summaries or reports**: “Generate a concise summary,” “Draft a formal report,” or “Write a brief email.”
* **Length**: “Keep it under 200 words,” or “Provide a detailed analysis.”

**Examples**

* Bad prompt: `What are the latest threats?`
* Good prompt: `List the top 5 emerging cyber threats relevant to financial services, with a brief explanation for each, presented as a bulleted list.`

**Use few-shot prompting**

Use few-shot prompting to teach a pattern or format without extensive fine-tuning. It is useful for tasks with limited data.

**What to do**

Provide several examples of the required input and output.

**Example prompt**

`You are a SOC analyst that needs to enrich CVE ${CVEId}, use the following structure:`

**Sample structures**

* **CVE Description**: Apache Struts 2.5.x before 2.5.14, 2.3.x before 2.3.34, and 2.x.x before 2.3.x.x.x.x allows remote attackers to execute arbitrary code via a crafted Content-Type header.
* **CVSS**: 9.8 (Critical). **Impact**: Remote Code Execution (RCE), potential for complete system compromise, data theft, and denial of service. Affects web applications built with Apache Struts, widely used in enterprise environments.
* **Risk Score**: 10/10 — Extremely High. Exploitability is high due to public exploits and widespread usage of the affected software.
* **CVE Description**: Microsoft Windows MSHTML Remote Code Execution Vulnerability. This vulnerability exists in the way the MSHTML engine handles specially crafted files. An attacker could host a specially crafted website or send a specially crafted document that, when opened, could allow remote code execution.
* **CVSS**: 8.8 (High). **Impact**: Remote Code Execution (RCE), arbitrary code execution in the current user context. Affects all Windows versions. It could lead to system compromise and data exfiltration. Phishing campaigns often exploit it.
* **Risk Score**: 9/10 — Very High. This is a widespread target. User interaction makes it a common attack vector.

4.  Click **Save**.

    The AI prompt task appears in the playbook editor.
5.  Connect the task by dragging and dropping a wire.

    To perform actions based on task results, add a conditional task immediately afterwards.
6. Click **Save Playbook**.

#### AI prompt task error handling

Configure error handling, including a return value when an AI prompt task fails. Failures can occur when the LLM times out, returns invalid output, exceeds a threshold, or is disabled.

The War Room logs the failure reason.

> **Note:** If an AI prompt task returns **`504 Error`** with status **`DEADLINE_EXCEEDED`**, it likely requires more processing time than the default allows.
>
> **Note:** Open the AI task's **Task Details** pane. Select **Advanced**, then increase **Execution timeout (seconds)** for the prompt complexity and expected response time. Complex tasks, such as a complete vulnerability report, may require increasing the default from 10 seconds to 120 seconds or more.
