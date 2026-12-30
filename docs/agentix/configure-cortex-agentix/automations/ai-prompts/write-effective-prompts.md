# Write effective prompts

Path: Cortex AgentiX Documentation > Configure Cortex AgentiX > Automations > AI Prompts > Write effective prompts
Source: https://cortex-docs.paloaltonetworks.com/cortex-agentix/configure-cortex-agentix/automations/ai-prompts/write-effective-prompts
Products: cortex-agentix
Summary: Write effective AI prompts for reliable automation results in Cortex AgentiX.
AI prompts enhance your playbooks with the reasoning capabilities of a Large Language Model (LLM). By adding an AI prompt, you can automate complex cognitive work such as summarizing massive raw logs, normalizing disparate data types into standard formats, and performing deep-dive threat feasibility analysis. These tasks transform raw incident data into actionable intelligence in seconds.

While highly capable at processing information, an AI prompt is a focused, single-step instruction. It is designed to work with the data already available in your issue context JSON. Unlike an autonomous AI Agent, a prompt task is not self-executing; it cannot independently browse the live internet, search for external issues, or trigger outgoing actions such as sending emails. Instead, it processes and interprets data within your playbook, generating high-quality outputs that you then use to drive subsequent automated actions and decision branches.

### **AI prompt capabilities and limitations**

Understanding what an AI prompt can and cannot do is essential for building effective automations. While the following table provides some common examples, you can use AI prompts for various other functions as well.

| What AI Prompts can do | What AI Prompts cannot do |
| --- | --- |
| Summarize and report For example: Write emails or create structured reports. | Take action For example: Cannot send emails or independently search for new issues. |
| Extract and normalize For example: Pull specific data (like IOCs) from raw text. | Access the internet For example: Cannot access URLs or live websites; you must provide the content. |
| Analyze context For example: Evaluate high-severity cases or analyze threats. | Create logic For example: Cannot create conditional branches on its own; it requires a follow-up logic step. |

### **Best practices for prompt construction**

To ensure the LLM provides reliable, accurate, and cost-effective results, use these strategies:

* Provide clear instructions: Explicitly state the task, such as extracting Indicators of Compromise (IOCs) or analyzing a post.
* Use dynamic inputs: Save on tokens and avoid passing the entire issue object. Enter $ in the prompt and search for only the specific keys needed for the task.
* Use the optimizer: Click the **Optimize** button in the prompt editor to refine wording and improve consistency using research-backed logic.

### **Bring live data to your prompts**

Connect your prompts to live playbook data to make them dynamic and contextual. By using dynamic inputs, you can weave specific variables directly into your prompt text to ensure the LLM has the precise incident context it needs to perform its task.

#### How to use dynamic inputs:

* Inline entry: Type the $ symbol or click the +$ button directly in the prompt editor.
* Search and select: A search bar will open. Type the "pretty name" of a field (e.g., "user name"). The system uses semantic matching to suggest the correct context key.
* Auto-mapping: When you select a field, the system automatically sets the input name and maps it to the correct path (for example, user_name maps to ${issue.user.name}).
* Visual feedback: Inputs appear as colored labels (chips). If a mapping becomes invalid, the chip will show an error state so you can quickly redefine it.

> **Note:** An AI prompt cannot create new context keys. It can only refer to existing keys. The output key is the only key an AI prompt can create. If a variable such as `${PostKey}` is not mapped to existing context data, it cannot be used in the prompt.

### **Follow up with logic**

Because an AI prompt cannot make decisions or execute tasks autonomously, it should be followed by a logic step in a playbook.

> **Note:** The LLM's response is always returned in a text format, even if you explicitly ask the LLM to return a structured format such as JSON. Therefore, the subsequent task in your playbook will have to parse the response to extract the relevant data.

For example, add a conditional task or parsing script immediately after the prompt to check the AI's text output. Once the response is parsed, if the AI's verdict is Malicious, the playbook can then branch to trigger a script that blocks an indicator or escalates a ticket to Critical.

### **Use built-in prompts**

To get started quickly, you can use these out-of-the-box example prompts designed to handle common security workflows, which can be used as-is or customized to fit your specific needs.

- Vulnerability Report Summary: Describe the vulnerability clearly, including its type, affected service/component, and any relevant technical details.
- Vulnerability Report Summary: Assess severity based on industry-standard metrics (e.g., CVSS score or equivalent).
- Vulnerability Report Summary: Evaluate exploitability, noting whether known public exploits exist and how easily the vulnerability could be leveraged in practice.
- Vulnerability Report Summary: Recommend remediation or mitigation steps to address the issue (e.g., patching, configuration changes, compensating controls).
- Vulnerability Report Summary: Then, prioritize all vulnerabilities based on a combination of: 1. Exploitability (known exploits, attack complexity, likelihood of exploitation). 2. Severity (potential impact if exploited). 3. Exposure level (e.g., internet-facing systems, critical internal services). 4. Provide a ranked list of vulnerabilities with a clear explanation of why each one should be prioritized. If applicable, highlight quick wins — high-risk vulnerabilities that can be easily fixed.
- Vulnerability Report Summary: Exploitability (known exploits, attack complexity, likelihood of exploitation).
- Vulnerability Report Summary: Severity (potential impact if exploited).
- Vulnerability Report Summary: Exposure level (e.g., internet-facing systems, critical internal services).
- Vulnerability Report Summary: Provide a ranked list of vulnerabilities with a clear explanation of why each one should be prioritized. If applicable, highlight quick wins — high-risk vulnerabilities that can be easily fixed.
- Malware Report Summary: Summarize the malware behavior across the entire attack kill chain (Initial Access -&gt; Execution -&gt; Persistence -&gt; Privilege Escalation -&gt; Defense Evasion -&gt; Credential Access -&gt; Discovery -&gt; Lateral Movement -&gt; Collection -&gt; Exfiltration -&gt; C2).
- Malware Report Summary: Map relevant behaviors and activities to the MITRE ATT&amp;CK framework where applicable.
- Malware Report Summary: Highlight any notable techniques, unusual behaviors, or key insights from the malware execution.
- Malware Report Summary: List any IOCs observed (domains, IPs, hashes, file paths, etc.).
- Malware Report Summary: Provide remediation recommendations based on observed behavior.
- Malware Report Summary: Suggest additional investigation steps or telemetry to collect if needed.
- Malware Report Summary: The final output should be detailed, well-structured, and actionable for incident response teams.
- Issue Summary and Remediation: Provide clear steps for resolving a security alert. — Provide detailed remediation steps for the security alert `${issue}` in a professional, well-structured format.
