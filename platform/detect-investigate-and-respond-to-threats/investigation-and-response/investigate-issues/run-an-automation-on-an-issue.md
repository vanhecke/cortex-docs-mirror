# Run an automation on an issue
> Run automations on issues to accelerate investigation and remediation in Cortex.
Applies to: XSIAM XDR CLOUD-PM CLOUD-RT AGENTIX
src: cortex-xsiam/detect-investigate-and-respond-to-threats/investigation-and-response/investigate-issues/run-an-automation-on-an-issue, cortex-xdr/detect-investigate-and-respond-to-threats/investigate-and-respond-to-cases/investigate-issues/run-an-automation-on-an-issue, cortex-cloud-posture-management/cases-and-issues/investigation-and-response/investigate-issues/run-an-automation-on-an-issue, cortex-cloud-runtime-security/cases-and-issues/investigation-and-response/investigate-issues/run-an-automation-on-an-issue, cortex-agentix/detect-investigate-and-respond-to-threats/investigation-and-response/investigate-issues/run-an-automation-on-an-issue

You can automate issue investigation and remediation in Cortex by running a playbook or Quick Action on one or more issues. Automations can help to improve efficiency by automating and standardizing your workflows, promoting consistent and effective case response and management. For example, automations can automatically remediate a case by interacting with a third-party integration or open tickets in a ticketing system such as Jira.

You can view the playbook that is running on an issue or the playbooks that have already run in the **Work Plan** for an issue. You can view Quick Actions in the **War Room** for an issue.

**Note:**
In addition to automation, some playbooks contain manual tasks that prompt the analyst for input. This enables you to enhance an automation workflow with analyst input.

[only XSIAM XDR AGENTIX]

You can run automations in the following ways:

[/only]

### **Manually run a playbook or Quick Action on one or more issues**

[only XSIAM XDR AGENTIX]

1.  Right-click one or more issues in the Issues table and select Run Automation.

    If there is currently an automation running on one or more of the selected issues, the **Run Automation** option does not appear. If an automation is running on the issue, but has been paused (for example, waiting for a user action), you can select to rerun the automation or select a new automation.
2. If the issues have an automation already assigned, choose Rerun current Automation or Select another Automation. If the issues do not have an automation assigned, Select Automation.
3. If you are not rerunning the current assigned automation, select an automation to run for the selected issue(s).
4. Click Run.

[/only]

[only CLOUD-PM CLOUD-RT]

1. Right-click one or more issues in the Issues table and select **Run Automation**.
2. If the issues have an automation already assigned, choose **Rerun current Automation** or **Select another Automation**. If the issues do not have an automation assigned, select **Select Automation**.
3. If you are not rerunning the current assigned automation, select an automation to run for the selected issue or issues.
4. Click **Run**.

[/only]

**Note:**
You can also manually select a playbook to run from the Issue **Work Plan** tab.

### **Apply automation rules**

[only XSIAM XDR AGENTIX]

You can create automation rules that automatically run a playbook or Quick Action when an issue is created that meets specific criteria. For more information, see [Create an automation rule](../../../configure-cortex-xsiam/automations/create-an-automation-rule.md).

For more information, see [Automation in Cortex](../../../configure-cortex-xsiam/automations/automation-in-cortex-xsiam.md).

[/only]

[only CLOUD-PM CLOUD-RT]

You can create automation rules that automatically run a playbook or Quick Action when an issue is created that meets specific criteria.

[/only]
