# Troubleshoot playbook performance
> Troubleshoot Cortex playbook performance, identify slow workflow tasks, and analyze execution data with XQL.
Applies to: XSIAM XDR CLOUD-PM CLOUD-RT AGENTIX
src: cortex-xsiam/configure-cortex-xsiam/automations/playbooks/build-your-playbook/test-your-playbook/troubleshoot-playbook-performance, cortex-xdr/detect-investigate-and-respond-to-threats/investigate-and-respond-to-cases/automation/playbooks/build-your-playbook/test-your-playbook/troubleshoot-playbook-performance, cortex-cloud-posture-management/cases-and-issues/investigation-and-response/automation/playbooks/build-your-playbook/test-your-playbook/troubleshoot-playbook-performance, cortex-cloud-runtime-security/cases-and-issues/investigation-and-response/automation/playbooks/build-your-playbook/test-your-playbook/troubleshoot-playbook-performance, cortex-agentix/configure-cortex-agentix/automations/playbooks/build-your-playbook/test-your-playbook/troubleshoot-playbook-performance

[only XSIAM]

Analyze Cortex XSIAM playbook metadata, including task inputs, outputs, storage use, and task types. Use this data to troubleshoot custom playbook performance, high CPU use, memory consumption, or disk usage.

### Analyze playbook performance with XQL datasets

Use XQL to track Cortex XSIAM playbook and script performance. XQL provides execution data for debugging, queries, and dashboards. The following datasets are available:

[/only]

[only XDR CLOUD-PM CLOUD-RT AGENTIX]

You can analyze playbook metadata such as tasks input and output, the amount of storage each task input/output uses, and the type of task. This is useful when troubleshooting your custom playbook if your system has slowed down and is using high CPU usage, memory, or storage (disk space).

### Get data from XQL datasets

You can leverage XQL for flexible and adjustable playbook and script tracking to provide performance and execution data for debugging. The following datasets are available for querying and dashboards:

[/only]

* playbook\_tasks: Data about failed tasks and tasks that were retried.
* playbook\_runs: Data about playbook runs and statuses.
* scripts\_and\_commands\_metrics: Data about scripts and commands used in playbook tasks.

[only XSIAM]

### Get Cortex XSIAM playbook metadata using the CLI

[/only]

[only XDR CLOUD-PM CLOUD-RT AGENTIX]

### Get playbook metadata using the CLI

[/only]

After an issue has been assigned to a playbook you can analyze it to see its tasks inputs/outputs storage. You can filter the data according to the KB used in each task input/output.

From the **Cases & Issues** → **Cases** page, in the **Case War Room** tab the following command in the CLI.

`!getInvPlaybookMetaData incidentId=<IssueId> minSize=<size of the data you want to return in KB. Default is 10>`

To view the playbook metadata that is used in issue number 964, in the CLI type `!getInvPlaybookMetaData incidentid="964" minSize="0"`.

[only XSIAM]

### Use the Troubleshooting Playbooks dashboard

[/only]

[only XDR CLOUD-PM CLOUD-RT AGENTIX]

### Troubleshooting Playbooks dashboard

[/only]

From the **Troubleshooting Playbooks** dashboard, you can view playbook and task errors, average playbook run time, and execution by status for manual and automated tasks. You can also pivot to the XQL view for more detailed data analysis.

[only XSIAM]

### Increase the timeout for AI prompt tasks

[/only]

[only XDR CLOUD-PM CLOUD-RT AGENTIX]

### Increase the execution timeout for AI prompt tasks

[/only]

AI prompt tasks have a default execution timeout of 10 seconds. If an AI prompt task returns a **`504 Error`** with the status **`DEADLINE_EXCEEDED`**, it is likely due to the task requiring more time to process than the default setting allows. To resolve this, open the Task Details pane of the AI task and select the Advanced tab, then increase the Execution timeout (seconds) value based on the complexity of the prompt and the expected length of the LLM response. For example, for complex tasks such as generating a full vulnerability report, you many need to increase the timeout from the 10 second default to 120 seconds or higher.
