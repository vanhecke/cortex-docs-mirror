# Best practices for playbooks
> Follow Cortex playbook best practices for reliable, maintainable automation.
Applies to: XSIAM XDR CLOUD-PM CLOUD-RT AGENTIX
src: cortex-xsiam/configure-cortex-xsiam/automations/playbooks/best-practices-for-playbooks, cortex-xdr/detect-investigate-and-respond-to-threats/investigate-and-respond-to-cases/automation/playbooks/best-practices-for-playbooks, cortex-cloud-posture-management/cases-and-issues/investigation-and-response/automation/playbooks/best-practices-for-playbooks, cortex-cloud-runtime-security/cases-and-issues/investigation-and-response/automation/playbooks/best-practices-for-playbooks, cortex-agentix/configure-cortex-agentix/automations/playbooks/best-practices-for-playbooks

Use these practices to build clear, efficient, and reliable playbooks.

Review them before creating workflows or optimizing existing playbooks.

### Build your playbook

**Use the Agentic Playbook Builder (preview) to create and manage playbooks**

The AI-powered Agentic Playbook Builder simplifies playbook creation and management through an intuitive, interactive experience. It enables you to generate, modify, and query playbooks with the Cortex Agentic Assistant natural language chat prompt. For example, within the chat, you can ask the agent to "Add a step to block the domain in Okta" or ask it to explain how a specific conditional branch operates.

**Note:**
The Agentic Playbook Builder preview feature is not enabled by default. To request access, contact [Cortex Product Management](mailto:dl-CortexAgentixDesignPartners@paloaltonetworks.com).

**Use clear task names and descriptions**

Describe tasks clearly for people unfamiliar with the workflow. Apply this to task names, descriptions, and the playbook description.

Users should understand the playbook by reading task names. They should not need to open every task.

| Clear | Unclear |
|---|---|
| **Check if the IP is Private** | **IP Check** |

**Define inputs and outputs properly**

* **Group related input fields.** Grouping provides context and clarifies each playbook flow.
* **Use PascalCase for input names.** Keep inherently capitalized terms uppercase. For example, use `EntityID` and `MITRETechnique`.
* **Define output sub-keys.** When configuring playbook outputs, configure sub-keys as much as possible, do not limit configuration to only the root keys. For example, instead of outputting `File`, output `File.Name`, `File.Size`, etc. This helps when viewing the outputs of the playbook within another playbook.

**Configure task inputs correctly**

Avoid Cortex Transform Language (DT) in **Get** input definitions.

[only XSIAM XDR CLOUD-RT AGENTIX]

Use a filter or transformer for complex processing whenever possible. Use [DT](https://xsoar.pan.dev/docs/integrations/dt) only when it simplifies the playbook or improves performance significantly.

[/only]

[only CLOUD-PM]

Use a filter or transformer for complex processing whenever possible. Use DT only when it simplifies the playbook or improves performance significantly.

[/only]

**Define playbook logic carefully**

**Avoid race conditions**

Do not run multiple context-setting scripts simultaneously for the same key. This includes `Set` and `SetAndHandleEmpty`.

Concurrent writes can overwrite data. Run tasks sequentially or use scripts that append values.

**Identify input sources**

Confirm whether task data is **As value** or **From Previous Tasks**. The latter reads from context.

[only XSIAM]

**Filter inputs efficiently**

[/only]

[only XDR CLOUD-PM CLOUD-RT AGENTIX]

**Filter inputs with correct context**

[/only]

Tasks take their inputs from the context, not directly from the previous tasks (even if it says from previous tasks). For an example of a task not receiving the right context, see this bug (since fixed) in a playbook:

The playbook begins by classifying the emails as internal or external. It then checks the reputation of external email addresses if any were found. That happens on the right side of the image. We expect that branch to run only if external addresses are found.

However, we did not apply a filter to the last task that gets the reputation on the right side:

This means that if both internal and external email addresses are found, we proceed with both branches (internal and external) of the playbook, and the task that gets the reputation runs without an applied filter, effectively taking all the emails we have in the inputs. The correct task input should have been:

[only XSIAM XDR]

[icon: transformerfortask]

[/only]

**Ignore case for input names**

Use the `ignore-case` option when possible. This avoids failures from value casing differences, such as `True` and `true`.

**Filter lists using `in` instead of `equals` or `contains`**

When working with two lists, if you need multiple items from list A which are also in list B use the `in` filter instead of the `equals` or `contains` filters.

| Correct Method | Incorrect Method |
|---|---|
| Get the IP addresses that are in the list of inputs.

| Get the IP addresses where the addresses contain the list. This is incorrect because they don't contain the list, they contain individual items from it. |

**Check for exists vs is equal to**

Differentiate between checking if a specific element exists versus checking if an element equals something. This is a common mistake that can lead to tests working in some situations, but not all.

| Correct Method | Incorrect Method |
|---|---|
| Check if any object where the NetworkType is External exists.

| Check if the NetworkType of the IP object is External. This is incorrect because the IP object may contain multiple IPs, some internal and some external.

|

[only XSIAM]

**Run tasks that include all types**

[/only]

[only XDR CLOUD-PM CLOUD-RT AGENTIX]

**Run tasks that include all object types**

[/only]

Run one or more tasks based on the object types versus running either one task or the other based on the type of one object.

| Correct Method | Incorrect Method |
|---|---|
| Check the existence of both object types and run tasks for the types found.

| Check if there is either an internal or an external IP, and take only one path even if both types exist.

|

**Define loops correctly**

Use [playbook loops](build-your-playbook/customize-your-playbook/configure-a-sub-playbook-loop.md) only when actions require specific data pairs.

[only XSIAM XDR CLOUD-PM CLOUD-RT]

| Correct Method Example | Incorrect Method Example |
|---|---|
| Either use filters and transformers or loop through each separate indicator to verify they're creating the correct relationships. | A user has a playbook that creates relationships for multiple indicator types. All indicator types and malware families are in their `${inputs.Domain}` and `${inputs.MFam}` playbook inputs.
The user wrongly assumes that when creating the relationships, the correct malware families in `${inputs.MFam}` correspond to the correct domains in ${inputs.Domain}.
[icon: inputa 2025]
|

[/only]

[only AGENTIX]

| Correct Method Example | Incorrect Method Example |
|---|---|
| Either use filters and transformers or loop through each separate indicator to verify they're creating the correct relationships. | A user has a playbook that creates relationships for multiple indicator types. All indicator types and malware families are in their `${inputs.Domain}` and `${inputs.MFam}` playbook inputs.
The user wrongly assumes that when creating the relationships, the correct malware families in `${inputs.MFam}` correspond to the correct domains in ${inputs.Domain}.

|

[/only]

### Optimize design and performance

**Use the latest playbook and script versions**

When resuming playbook work, verify that you use the latest version. Reattach detached playbooks and update them before editing.

If you retain a custom version, review release notes. Copy relevant out-of-the-box changes into your version.

**Warning:**
Reattaching a detached playbook overwrites customizations when it updates.

Update scripts and integration commands to their current versions. A yellow triangle identifies deprecated or outdated tasks.

[icon: outdated tasks]

**Break up large playbooks**

If a playbook has more than thirty tasks, consider breaking the tasks into multiple sub-playbooks. Sub-playbooks can be reused, managed easily when upgrading, and they make it easier to follow the main playbook.

Sub-playbooks are playbooks that are used from within a parent playbook, as building blocks. The parent playbook is the main playbook that runs on the investigation, and each sub-playbook has a specific goal/responsibility.

* Parent playbooks usually have a `closeInvestigation` task at the end because they are the main playbook for that issue.
* Parent playbooks usually contain inputs that are passed down to sub-playbooks. Certain `True`/`False` flags may come from the parent playbook inputs.

**Remove unused tasks**

Remove tasks not connected to the workflow from production playbooks.

**Run in quiet mode**

Use quiet mode to reduce issue size and improve execution speed. Use it for indicator enrichment in job-based playbooks.

**Extract indicators only when needed**

When indicator extraction is enabled for a playbook task, the task by default tries to extract all indicator types from the task Results. (The Results entry is the information printed to the War Room, not the outputs of the task). Extracting all indicator types can slow down the playbook, so it is important to only extract indicators as needed.

For example, for the ParseEmailFilesV2 script which prints email information to the War Room, extraction should be enabled in order to extract email addresses, URLs, and other indicators. However, if your task runs the Sleep script, there is no point in extracting indicators.

Set **Indicator Extraction mode** to **None** in the task **Advanced** tab when extraction is unnecessary.

**Use retries**

Use retries when a task may temporarily fail but should later succeed. Retries help with network interruptions, service downtime, and rate limits.

**Note:**
Retries do not support data collection email delivery errors. They only retry automation execution failures.

[only XSIAM AGENTIX]

**Use polling**

Use polling to monitor a process or condition over time. It helps playbooks wait for asynchronous tasks or required states.

Common uses include waiting for jobs to finish or systems to reach a target state.

[/only]

**Minimize disk, CPU, and API usage**

Review the following:

* Can tasks run in parallel rather than sequentially?
* Are timeouts, search windows, and intervals realistic?
* Can one API call replace multiple calls?
* Can an integration accept arrays instead of repeated task runs?
* Is the data already available instead of being stored twice?
* Can you avoid a loop or unnecessary extraction?

**Get data from XQL datasets**

Use XQL to track playbook and script performance. These datasets support queries and dashboards:

* `playbook_tasks`: Failed and retried tasks.
* `playbook_runs`: Playbook runs and statuses.
* `scripts_and_commands_metrics`: Scripts and commands used in playbook tasks.
