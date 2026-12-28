---
description: Use the War Room to collaborate during an issue investigation.
tags:
  - cortex-cloud-posture
  - cortex-cloud
---

# Use the War Room in an investigation

The War Room contains an audit trail of all automatic or manual actions that take place in a case or issue. A War Room is where you can review and interact with your case or issue. Cortex Cloud provides machine learning insights to suggest the most effective analysts and command-sets. Each case and issue has a unique War Room.

<figure><img src="https://1107972533-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FHpcayc1yGiwVhvGJ7DK1%2Fuploads%2Fgit-blob-52402a970141d0c0493068be892b8d9d5aaf65cb%2FScreenshot%202026-07-27%20at%2022.12.13.png?alt=media" alt=""><figcaption></figcaption></figure>

Within Cortex Cloud, real-time investigation is facilitated through the War Room, which is powered by ChatOps. In the War Room you can take the following actions:

* Run real-time security actions through the CLI, without switching consoles.
* Run security playbooks, scripts, and commands.
* Collaborate and execute remote actions across integrated products.
* Capture case context from different sources.
* Document all actions in one source.
* Communicate with others for joint investigations.

{% hint style="info" %}
### Note

The case War Room is usually used for communication capabilities, but unlike the issue War Room, it does not include playbook specific entries. The case War Room enables you to investigate an entire case, not just an issue.
{% endhint %}

Every case has a War Room, but every user has access, subject to permissions, to a private War Room called the Playground.

### The Playground

The Playground is a non-production environment where you can safely develop and test data, such as scripts, APIs, and commands. It is an investigation area that is not connected to a live (active) investigation.

To access the Playground, do one of the following:

* Go to **Investigation & Response** → **Automation** → **Playground**.
* In any browser, type `https://<tenant>.<region>.paloaltonetworks.com/playground`.

{% hint style="info" %}
### Tip

In the Playground, you can clear the context data, if needed, which deletes everything in the Playground context data, but does not affect the actual issue or case. To clear the context, run `!DeleteContext all=yes'` from the CLI or click **Clear Context Data** while viewing the context data.
{% endhint %}

### The War Room

When you open the War Room, you can see all the actions taken on a case, such as commands and notes in several formats such as Markdown, and HTML. When Markdown, HTML, or geographical information is received, the content is displayed in the relevant format.

To view specific data entries, you can filter entries by selecting the relevant checkbox, such as:

* **Chats**: Shows communication between team members.
* **Notes**: Any entries marked as notes.
* **Files**: Anything uploaded to the War Room in a playbook, script, or by the analyst.
* **Issue History**: Any issue field that was modified.
* **Commands and playbook tasks**: Any actions taken by playbook tasks or run manually by the analyst.
* **Tags**: Any tags added to the investigation.

{% hint style="info" %}
### Note

Cortex Cloud does not index notes and chats.
{% endhint %}

In each War Room entry, you can take the following actions:

<table><thead><tr><th width="213">Action</th><th>Description</th></tr></thead><tbody><tr><td>Mark as note</td><td><p>Marks the entry as a note, which can help you understand why certain action was taken and assist future decisions.</p><p>You can also add a note by doing the following:</p><ul><li>Upload a file to the War Room by selecting Mark as Note.</li><li>If the Issue Overview tab includes a NOTES section, add it to the section.</li><li><p>In a playbook task (Advanced tab)</p><p>Tasks can be automatically added from script outputs as notes.</p></li><li><p>In the CLI by running the <code>!markAsNote entryIDs=&#x3C;ID of the war room entry></code> command.</p><p>In the relevant War Room entry, click Copy to CLI to retrieve the <code>ID of the War Room entry</code>.</p></li></ul><p>When marked as a note, it is highlighted, so you can easily find them in the War Room or the Issue Overview tab.</p></td></tr><tr><td>View artifact in new tab</td><td>Opens a new tab for the artifact.</td></tr><tr><td>Detach from task</td><td>Removes a task from the artifact.</td></tr><tr><td>Attach to a task</td><td>Adds a task to the artifact.</td></tr><tr><td>Add tags</td><td>Add any relevant tags to use that help you find relevant information.</td></tr><tr><td>Copy to CLI</td><td><ul><li>ID: Entry IDs are used to uniquely identify War Room entries and take the format <code>&#x3C;ENTRY_IDENTIFER>@&#x3C;CASE_ID></code>, for example, <code>54925dc3-a972-4489-8bef-793331fa6c77@1</code>. Many out-of-the-box commands and scripts use entry IDs arguments to pass in files as inputs.</li><li>URL: Copy the URL which is a direct link to the War Room entry</li></ul><p>To find the entry ID or URL of an entry in the War Room, click on the vertical ellipsis icon at the upper right of the entry, then copy the value.</p></td></tr></tbody></table>

### Run Commands in the War Room CLI

Cortex Cloud enables you to run system commands, integration commands, and scripts from an integrated command line interface (CLI), which enables you to make comments in your case (in plain text or Markdown) and to execute automation scripts, system commands, and integration commands.

In the CLI, you can run various commands by typing the following:

<table><thead><tr><th width="106">Action</th><th>Description</th></tr></thead><tbody><tr><td><code>!</code></td><td>Runs integration commands, scripts, and built-in commands, such as adding evidence and assigning an analyst.</td></tr></tbody></table>

You can find relevant commands, scripts, and arguments with the CLI’s auto-complete feature. This also includes fuzzy searching to help you find relevant commands based on keywords. If you type the exclamation mark (**!**) and start typing, autocomplete populates with options that might suit your needs.

{% hint style="info" %}
### Tip

You can use the up/down arrow buttons in the CLI to do a reverse history search for previous commands with the same prefix.
{% endhint %}

<details>

<summary>Special characters</summary>

To use `\, \n, \t, \r, ", ^, :,` comma, and space, place them within single or double quotes and use an escape character `\`.

</details>

<details>

<summary>Common arguments</summary>

The following common arguments are available for every script run from the CLI.

<table><thead><tr><th width="176">Argument Name</th><th>Description</th></tr></thead><tbody><tr><td><code>auto-extract</code></td><td>Whether or when to extract indicators. Possible values are <code>inline</code>, <code>outofBand</code>, and <code>none</code>.</td></tr><tr><td><code>execution-password</code></td><td>Supplies a password to run a password-protected script.</td></tr><tr><td><code>execution-timeout</code></td><td>Defines how long a command waits in seconds before it times out.</td></tr><tr><td><code>extend-context</code></td><td>Select which information from the raw JSON you want to add to the context data.</td></tr><tr><td><code>ignore-outputs</code></td><td>If set to <code>true</code>, it does not store outputs in the context besides extend context.</td></tr><tr><td><code>raw-response</code></td><td>If set to <code>true</code>, it returns the raw JSON result from the script.</td></tr><tr><td><code>retry-count</code></td><td>Determines how many times the script attempts to run before generating an error.</td></tr><tr><td><code>retry-interval</code></td><td>Determines the wait time in seconds between each script execution.</td></tr><tr><td><code>using</code></td><td>Selects which integration instance runs the command.</td></tr><tr><td><code>using-brand</code></td><td>Selects which integration runs the command.</td></tr><tr><td><code>using-category</code></td><td>Selects which category of integrations runs the command.</td></tr></tbody></table>

</details>

<details>

<summary>Access attributes in the Unified Asset Inventory</summary>

Commands you run in the War Room can automatically populate parameters such as region, account id, and tags, based on asset data. Commands can reference UIA attributes for the relevant asset or assets in the issue context and use those attributes as input. The issue must contain the relevant `Asset ID`.

The syntax to reference attributes in the UAI is `${asset.xdm.asset.attributename}`. To find the property path in the XDM data set, see the asset data card for the asset in the **Inventory** page. For example, to print the region for the asset, enter `!print value=${asset.xdm.asset.cloud.region}`. You can also run commands and scripts directly on the asset using `${asset.xdm.asset}`.

</details>

<details>

<summary>Run commands in the Automations browser</summary>

You can view and run commands and scripts, but not system commands, operations, and notifications, in the **Automations Browser**, by clicking the exclamation icon next to the CLI.

The **Automations Browser** enables you to run commands and all associated arguments. In each argument, you can hardcode the value or use a dynamic value.

</details>

<details>

<summary>Examples using the CLI</summary>

To run the print script with a value of `"hello"` and the key `a` from the context:

```programlisting
!Print value="hello ${a}"
```

To run the Python command returning Hello World using escape characters:

```programlisting
!py script="demisto.results(\"hello world\")"
```

To run the Python command returning Hello World using backticks:

```programlisting
!py script=`demisto.results("hello world")`
```

</details>
