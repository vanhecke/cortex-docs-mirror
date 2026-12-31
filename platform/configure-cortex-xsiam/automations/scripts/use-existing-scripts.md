# Use existing scripts
> Find, review, and reuse existing Cortex automation scripts.
Applies to: XSIAM CLOUD-PM AGENTIX
Other versions: XDR CLOUD-RT `../../../detect-investigate-and-respond-to-threats/investigate-and-respond-to-cases/automation/scripts/use-existing-scripts.md`
src: cortex-xsiam/configure-cortex-xsiam/automations/scripts/use-existing-scripts, cortex-cloud-posture-management/cases-and-issues/investigation-and-response/automation/scripts/use-existing-scripts, cortex-agentix/configure-cortex-agentix/automations/scripts/use-exisiting-scripts

[only XSIAM CLOUD-PM]

Using or modifying an existing script enables you to quickly leverage proven functionality and save significant time and effort developing a new script from scratch.

For example, you can use scripts from the Base and Common Scripts content packs that provide basic and reusable functions that can streamline your playbook development.

[/only]

[only AGENTIX]

Using or modifying an existing script lets you reuse proven functionality. This saves development time.

Base and Common Scripts content packs provide reusable functions for playbook development.

[/only]

**Common scripts**

[only XSIAM CLOUD-PM]

Filter and sort the table

Use the filter bar at the top of the Secrets table to narrow results by any filterable column. Common filtering strategies include:

**By severity:** Filter to Critical and High severity to focus on the most impactful secrets exposures

**By secret type:** Filter to a specific secret type (such as AWS Access Key) to scope remediation to a single credential category

*   **By branch:** Filter to the main or production branch to focus on secrets that affect production-bound code

    **By resolution status:** Filter to New to identify untriaged secrets issues, or to In Progress to monitor active remediation

    **By secret validation:** Filter to Valid or Privileged to identify confirmed active credentials that require immediate revocation

    You can copy the script and add new functions/variables, or add your functions to the **CommonUserServer** script. You can also use your scripts to override the existing scripts in the **CommonServer** script.
*   **CommonServerPython**

[/only]

[only AGENTIX]

*   CommonServer

    The CommonServer script contains JavaScript functions for scripts and integrations.

    It includes functions such as **`appendContext`**, **`executeCommand`**, and **`returnResults`**.

    Copy the script to add functions or variables. Add your functions to CommonServerUser. You can also override CommonServer functions in your own scripts.
*   CommonServerPython

[/only]

    The **CommonServerPython** script contains Python functions that can be used when writing your scripts and integrations.

    The script contains over 400 functions, such as **`appendContext`**, **`vtCountPositives`** (which counts the number of detected URLs in the War Room entry), and **`datetime_to_string`**, (which converts a DateTime object into a string).

    You can copy the script and add new functions/variables, or add your functions to the **CommonServerUserPython** script. You can also use your scripts to override the existing scripts in the **CommonServerPython** script.
*   **CommonServerPowerShell**

    The **CommonServerPowerShell** script contains PowerShell arguments/functions that can be used when writing your scripts and integrations.

    The script contains many arguments/functions, such as **`SetIntegrationContext`**, **`Write-HostToLog`** (which writes to the demisto.log), and **`ReturnOutputs`** (which returns results to the user more intuitively).

    You can copy the script and add new arguments/functions or add your own to the **CommonServerUserPowerShell** script. You can also use your scripts to override the existing scripts in the **CommonServerPowerShell** script.

1. Navigate to **Investigation & Response** → **Automation** → **Scripts** and in the **Scripts Library** search for the script you want to use.
   * Use the free text in the search box to find an existing script. From the search drop-down, you can:
     * Perform a basic search by **Basic** (name and tag), **Name**, or **Tag**.
     * Perform an advanced search for specific words **In Script** or **Everywhere** (including the script name and tags).
   * You can search for an exact match of the script name by putting quotation marks around the search text. For example, searching for **`"AddKeyToList"`** returns the script with that name. You can search for more than one exact match by including the logical operator "or" in between your search texts in quotation marks. For example, searching for **`"AnalyzeTimestampIntervals" or "AddKeyToList"`** returns the two scripts with those names. Wildcards are not supported in free text search.
   * You can sort the scripts in the library alphabetically, by modified date, by system, or custom, and you can filter for disabled or deprecated scripts.
   * The [Script Helper](https://xsoar.pan.dev/docs/concepts/xsoar-ide#the-script-helper) also provides a list of available alphabetically ordered commands and scripts.
2.  Click **Edit**. If the script you want to use is locked, you first need to duplicate it.

    If a script is installed from a content pack, by default, the script is locked, which means that it is not editable.
3.  In the **Agentic Assistant** pane, start a conversation with the Automation Engineer agent to edit the script, or manually edit the script code and define the script settings.

[only XSIAM]

    For more information, see [Automation Engineer for scripts](accelerate-script-development-using-the-automation-engineer-agent.md). For details about script settings, see [Create a script](create-a-script.md).
4. Save the script version.
5. (Recommended) Validate your script.
   1. Click **Test**.
   2.  In the **Arguments** section, provide values for any inputs your prompt requires. These inputs are used to simulate how the script will behave in a live playbook, or how the script registered as an Action and assigned to an Agent will run as part of an executed plan.

[/only]

[only CLOUD-PM]

    For more information, see [Accelerate script development using the Automation Engineer agent](accelerate-script-development-using-the-automation-engineer-agent.md). For details about script settings, see [Create a script](create-a-script.md).
4. Save the script version.
5. (Recommended) Validate your script.
   1. Click **Test**.
   2.  In the **Arguments** section, provide values for any inputs your prompt requires. These inputs are used to simulate how the script will behave in a live playbook, or how the script registered as an Action and assigned to an Agent will run as part of an executed plan.

[/only]

[only AGENTIX]

    For more information, see [Accelerate script development using the Automation Engineer agent](accelerate-script-development-using-the-automation-engineer-agent.md). For script settings, see [Create a Script](../../../configure-cortex-agentix/automations/scripts/create-a-script.md).
4. Save the script version.
5. (Recommended) Validate your script.
   1. Click Test.
   2.  In the Arguments section, provide values for any inputs your prompt requires. These inputs are used to simulate how the script will behave in a live playbook, or how the script registered as an Action and assigned to an Agent will run as part of an executed plan.

[/only]

       You can add input values manually.
   3.  Click **Run**.

[only XSIAM]

       The scripts are executed in the Playground. Review the script's output to validate its behavior and ensure it produces the expected results. The output is typically a text summary or another structured format that you have defined.

[/only]

[only CLOUD-PM AGENTIX]

       The scripts are executed in the Playground. Review the output generated by the script to validate its behavior and ensure it produces the expected results. The output is typically a text summary or another structured format that you have defined.

[/only]

       In each run result, you can take the following actions:

[only XSIAM]

| Action | Description |
|---|---|
| Edit | Edit the entry, mark it as a note, preview it, or delete it. |
| Mark as note | Marks the entry as a note, which can help you understand why certain action was taken and assist future decisions.
When marked as a note, it is highlighted, so you can easily find it in the War Room or the **Issue Overview** tab.
|
| View artifact in new tab | Opens a new tab for the artifact. |
| Add tags | Add any relevant tags to use that help you find relevant information. |
6. (Optional) Click next to the Edit button, then select Register new Action to register the script as an action and make it available to agents. For more information, see [Manage actions](../../configure-the-cortex-agentic-assistant-1/agents-hub/manage-actions.md).

[/only]

[only CLOUD-PM]

| Action | Description |
|---|---|
| Edit | Edit the entry, mark it as a note, preview it, or delete it. |
| Mark as note | Marks the entry as a note, which can help you understand why certain action was taken and assist future decisions.
When marked as a note, it is highlighted, so you can easily find it in the War Room or the **Issue Overview** tab.
|
| View artifact in new tab | Opens a new tab for the artifact. |
| Add tags | Add any relevant tags to use that help you find relevant information. |
6. (Optional) Click [icon: three dots dark] next to the **Edit** button and select **Register new Action** to register the script as an action and make it available for agents. For more information, see [Manage actions](../../configure-the-cortex-agentic-assistant-1/agents-hub/manage-actions.md).

[/only]

[only AGENTIX]

| Action | Description |
|---|---|
| Edit | Edit the entry, mark it as a note, preview it, or delete it. |
| Mark as note | Marks the entry as a note, which can help you understand why certain action was taken and assist future decisions.
When marked as a note, it is highlighted, so you can easily find it in the War Room or the Issue Overview tab.
|
| View artifact in new tab | Opens a new tab for the artifact. |
| Add tags | Add any relevant tags to use that help you find relevant information. |
6. (Optional) Click [[icon: three dots dark]](https://docs-cortex.paloaltonetworks.com/viewer/attachment/2iKvnhFnGXeKYHSA2AFcVw/YXzcXVYKRu5liG_JqkzJog-2iKvnhFnGXeKYHSA2AFcVw) next to the Edit button and select Register new Action to register the script as an action and make it available for agents. For more information, see [Manage actions](../../configure-the-cortex-agentic-assistant-1/agents-hub/manage-actions.md).

[/only]
