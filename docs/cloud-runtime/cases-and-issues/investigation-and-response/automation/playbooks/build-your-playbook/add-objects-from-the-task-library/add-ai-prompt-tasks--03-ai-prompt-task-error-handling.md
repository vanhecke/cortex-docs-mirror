# Add AI Prompt tasks

Path: Cortex Cloud Runtime Security > Cases and issues > Investigation and response > Automation > Playbooks > Build your playbook > Add objects from the Task Library > Add AI Prompt tasks
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-runtime-security/cases-and-issues/investigation-and-response/automation/playbooks/build-your-playbook/add-objects-from-the-task-library/add-ai-prompt-tasks
Products: cortex-cloud, cortex-cloud-runtime
Summary: Add AI Prompt tasks to automate AI-assisted workflows.
Part: 3 of 3
- **Inputs**: **Prompt**: Define a natural language prompt passed to the LLM with inputs. Mark input placeholders with square brackets, such as `[input]`.
- **Inputs**: **Extracted Inputs**: Lists inputs defined in the prompt, in the same order. Set each input with a context path or specific value. You can set an input as a variable using `${<input name>}`. Mandatory inputs have an asterisk.
> **NOTE:** For tenants with Frontier LLM capabilities, you can select an AI model. Available models include Flash, Thinking, and Pro.
                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   |
| **Outputs**  | Includes:
- **Context path:** The issue field the task results are saved to. For example, **issue.AIseverity**. This enables tasks that follow to locate the correct context and use that context as input.
- **Description** (Optional): Description of the output.
- **Type** (Optional): **Unknown**, **String**, **Number**, **Date**, **Boolean.**
- **Use Structured output** (Optional) You can configure the AI prompt task output to enforce a specific JSON structure by providing a custom JSON schema. This ensures the model's response matches your required format, allowing subsequent playbook tasks to successfully use the output. When you select **Use structured output** in the **Outputs** tab you are provided with a JSON template that you can edit or replace entirely. **Schema rules** Available top-level keys: - “type” - “properties” - “required” - “additionalProperties” The top-level “type” must be “object.” A nested “type” must be one of the following - array - boolean - integer - null - number - object - string If your JSON includes an invalid type, an error message appears and provides a list of the correct types.
                                                                                                                                                                                                                                                                                                                                     |
| **Advanced** | Includes:
- **Register as case timeline record**: If enabled, the results of the task execution appear as a record in the case timeline. If enabled, you must enter a **Record name.** You have the option of adding an **Effective time**, **Description**, **Tags**, and marking the record as evidence and adding an evidence comment. NOTE: Only enter an **Effective time** if you want the same exact time recorded every time the playbook task executes.
- **Extend Issue context**: Appends extracted action results to the context. For example, `"newContextKey1=path1::newContextKey2=path2"` returns `[path1:'aaa',path2: 'bbb', newContexKey1: 'aaa',newContextKey2:'bbb']`.
- **Ignore outputs**: When `true`, outputs are not stored in context, except extended outputs.
- **Execution timeout (seconds)**: Sets the command execution timeout. Default: `10` seconds.
- **Indicator Extraction mode**: Choose when to extract indicators: - **Use system default**: The default setting. - **None**: Do not extract indicators. - **Inline**: Extract before other playbook tasks. - **Out of band**: Extract while other tasks run.
- **Mark results as note**
- **Run without a worker**
- **Skip this branch if this script/playbook is unavailable**
- **Quiet Mode**: Tasks do not display inputs or outputs, or extract indicators. Errors and warnings remain documented. Turn quiet mode on or off at the task or playbook level.
 |
| **Details**  | Includes:
- **Tag the result with**: Add a tag to the task result. Use the tag to filter War Room entries.
- **Task description (Markdown supported)**: Describe the task. You can include context data objects. For example, use a recipient email address in a communication task. The object value reflects the context whenever the task runs.
                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                           |
| **Timers**   | Includes:
- **Timer.start**: Trigger sending a message or survey to recipients. Change this trigger or add a trigger for `Timer.stop` or `Timer.pause`. Select the trigger timer field from the drop-down list.
- **Add Trigger**: Add other trigger timer fields from the drop-down list.
                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| **On Error** | Includes:
- **Number of retries**: Number of retries after an error. Default: `0`.
- **Retry interval (seconds)**: Wait time between retries. Default: `30` seconds. The maximum is `800` seconds (13.3 minutes). Values above `800` are limited to `800`.
                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            |

**Prompt Helper tips**

**Be clear and specific**

Tell the AI exactly what you need. Treat it like a new team member. More precise requests produce better results.

**What to do**

Avoid vague requests such as “Tell me about malware.” Specify:

* **Goal**: For example, summarize, identify, explain, or generate ideas.
* **Topic**: For example, phishing emails, vulnerability reports, or security policies.
* **Details**: For example, last week's incidents, non-technical executives, or critical threats.

**Examples**

* Bad prompt: `Tell me about that virus ${VirusName}.`
* Good prompt: `Analyze the attached malware report from ${Path} and summarize the key indicators of compromise (IOCs) for our incident response team.`

**Provide context and background**

Give the AI the full picture. Background information explains the reason for your request.

**What to do**

Include relevant details, such as:

* **Role**: For example, “Act as a security analyst,” “You are a CISO,” or “As a technical writer.”
* **Audience**: For example, a technical audience, a board meeting, or a general user.
* **Key information**: For example, recent network scan results or new compliance regulations.

**Examples**

* Bad prompt: `Write a report.`
* Good prompt: `You are a cybersecurity consultant. Write a brief executive summary report for our CEO detailing the top three critical vulnerabilities identified in our recent penetration test report from ${Path} and suggest immediate actions.`

**Ask for the desired format**

State the required output structure. This reduces reformatting work.

**What to do**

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
