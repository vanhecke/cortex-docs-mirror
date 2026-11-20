---
description: Cortex XSIAM integration command design, arguments, and outputs.
tags:
  - cortex-xsiam
---

# Integration commands

Alongside issue and indicator fetching, integrations can expose product APIs as Cortex XSIAM commands.

Every command accepts inputs, called arguments, and returns outputs.

Use the naming convention `!vendor-object-action` for command names. Use [kebab-case](https://medium.com/better-programming/string-case-styles-camel-pascal-snake-and-kebab-case-981407998841). For example, a HelloWorld command that lists example issues is named `!helloworld-alert-list`.

Integration commands are used in the following ways in Cortex XSIAM:

* **Playbooks:** Use integration commands in playbook tasks.
* **Command-line interface (CLI):** Run commands manually in an issue from the War Room by entering `!commandname` and its arguments.

Users typically combine both methods. Use playbooks to automate processes. Use the CLI to investigate data manually.

Design command arguments and outputs carefully. Follow the practices on this page.

### Cortex XSIAM integration command design

Each command should ideally make one API call to the product. This approach simplifies partial failures. Implement multi-step logic in playbooks when possible.

Ensure commands are fast and non-blocking. Commands should return within two to three seconds. Longer execution can affect Cortex XSIAM performance.

{% hint style="warning" %}
**Important**

Do not use sleep() in your code. For commands that take longer to run, use one of these options:

* Make the commands asynchronous and implement a [generic polling](https://app.gitbook.com/s/AEIjuYE3RXcIfmuQnBbm/learn-about-cortex-xsiam/readme) mechanism, as used in the [HelloWorld](https://github.com/demisto/content/blob/master/Packs/HelloWorld/Integrations/HelloWorld/HelloWorld.py) integration. For example, if you need to run a search across your endpoints, instead of a single command that waits until the search is completed, you should implement three separate commands.
  * A command that triggers the search and returns a job ID immediately as output. For example, `!helloworld-start-scan`.
  * A command that checks the status of the job, taking the job ID as input. For example, `!helloworld-scan-status`.
  * A command that retrieves the results of a job when it's complete, taking the job ID as input. For example, `!helloworld-scan-results`.
* Use [long-running containers](../advanced-topics/long-running-containers) for services that require persistent connections or listening TCP ports, such as Slack.
{% endhint %}

Some commands perform common actions across several use cases. For example, reputation commands return enrichment and reputation data for indicators such as IP addresses. Use the standardized names, inputs, and outputs for these commands. See [Generic commands](generic-commands) and [DBotScore](reputation-and-dbot-score).

### Cortex XSIAM integration command arguments

Arguments are command inputs. They can be mandatory or optional, with default or predefined values. For details, see [Metadata YAML file](../components/integration-metadata-yaml-file).

Command arguments should be named using [snake\_case](https://medium.com/better-programming/string-case-styles-camel-pascal-snake-and-kebab-case-981407998841).

Consider how users invoke each command. When a user or playbook provides an input, ensure its value is easy to obtain. The value should be familiar to the user or come from another command's output.

Match argument values to the product user interface, not necessarily its API. For example, if the product uses `Low`, `Medium`, and `High`, but its API expects `1`, `2`, and `3`, accept the labels and convert them in the integration. This keeps the integration familiar to users.

Avoid requiring security operations center (SOC) analysts to switch consoles for input values. Provide a way to retrieve required data from Cortex XSIAM.

For example, a firewall-policy command might accept a policy ID and an allow-or-deny action. Set predefined action values. Users might know a policy name but not its ID. Provide another command that lists policies and IDs, or retrieves an ID from a name. This lets users stay in Cortex XSIAM.

### Cortex XSIAM integration command outputs

Every automation script and integration command can return these output types:

*   Human readable

    Human-readable output appears in the War Room. Show the subset of data most useful to the SOC analyst. Use the same familiar fields as the product interface. Put the most relevant fields in the leftmost columns.
*   Context data

    Outputs are also stored as structured, JSON-backed data in an incident. Other playbook tasks and CLI commands can use this data as input.

    The context stores results from every integration command and automation script. Whether a command runs from the CLI or a playbook task, its result is stored in the issue or playground context. For example, `!whois query="cnn.com"` returns data and stores the result in the context.
* Additional outputs, such as images or files.

Format outputs for both people and machines. Follow these practices:

* Keep human-readable data concise. Remove data that is not useful to analysts. Present the remaining data clearly. Use `tableToMarkdown()` to format lists as tables, filter and order columns, and improve column headers.
* Keep context data organized:
  * Use a prefix such as `VendorName.Entitytype`. For example, a `HelloWorld` Pack returning hosts uses `HelloWorld.Host`.
  * Use [CommandResults](python-code-conventions) to return formatted data. Use `outputs_key_field` to identify primary keys.
  * Follow [Standard Context](context-standards).

More information is available about [context and outputs](context-and-outputs).

When returning files, use the correct output type:

* `Files` are potentially malicious files, such as possible phishing attachments. Cortex XSIAM automatically enriches them using configured threat-intelligence sources and detonates them in sandboxes. See [Mandatory context standards](../context-standards#UUID-57b3a4f0-fd98-9b0f-af6e-aa954c13889d).
* `InfoFiles` are non-malicious files, such as reports, CSV files, and other API artifacts. Cortex XSIAM does not automatically enrich or detonate them. See [Mandatory context standards](../context-standards#UUID-57b3a4f0-fd98-9b0f-af6e-aa954c13889d).

### Built-in Cortex XSIAM filters and commands

Use these built-in elements to support investigation and response.

<details>

<summary>getEntries filter</summary>

Use this filter to fetch issue entries in a script. If you omit the issue ID, the script uses the current issue. Add filters to limit results.

| Filter          | Description                                                                                                                                                                                                      |
| --------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| pageSize        | The number of entries to return.                                                                                                                                                                                 |
| lastId          | Return entries starting from the specified entry ID and backward.                                                                                                                                                |
| firstID         | Return entries starting from the specified entry ID and forward.                                                                                                                                                 |
| selectedEntryID | Return entries before and after the specified entry ID.                                                                                                                                                          |
| categories      | Return entries with the specified categories (array). `{commandAndResults, playbookTaskResult, playbookTaskStartAndDone, playbookErrors, justFound, deleted, incidentInfo, chats, evidence, notes, attachments}` |
| tags            | Return entries with the specified tags (array).                                                                                                                                                                  |
| users           | Return entries with the specified users (array).                                                                                                                                                                 |
| tagsAndOperator | Return entries that include all specified tags.                                                                                                                                                                  |
| fromTime        | Return entries from this time and forward.                                                                                                                                                                       |
| parentID        | The ID of the parent entry.                                                                                                                                                                                      |

#### Get entries marked as notes

```python
res = demisto.executeCommand("getEntries", {"filter": {"categories": ["notes"]}})
demisto.results(str(res))
```

Response

```python
[{
        u 'Category': u 'Builtin',
        u 'ModuleName': u 'InnerServicesModule',
        u 'System': u '',
        u 'Note': True,
        u 'Version': 2,
        u 'ReadableContentsFormat': u '',
        u 'Type': 1,
        u 'Metadata': {
            u 'reputationSize': 0,
            u 'startDate': u '0001-01-01T00:00:00Z',
            u 'recurrent': False,
            u 'sortValues': None,
            u 'file': u '',
            u 'retryTime': u '0001-01-01T00:00:00Z',
            u 'previousAllReadWrite': False,
            u 'endingDate': u '0001-01-01T00:00:00Z',
            u 'id': u '96@42646',
            u 'contents': u '',
            u 'cronView': False,
            u 'category': u 'chat',
            u 'note': True,
            u 'isTodo': False,
            u 'format': u 'markdown',
            u 'system': u '',
            u 'mirrored': False,
            u 'hasRole': False,
            u 'pinned': False,
            u 'instance': u 'Builtin',
            u 'version': 2,
            u 'parentId': u '',
            u 'type': 1,
            u 'brand': u 'Builtin',
            u 'timezoneOffset': 0,
            u 'scheduled': False,
            u 'parentEntryTruncated': False,
            u 'previousRoles': None,
            u 'allRead': False,
            u 'allReadWrite': False,
            u 'incidentCreationTime': u '0001-01-01T00:00:00Z',
            u 'ShardID': 0,
            u 'reputations': None,
            u 'user': u 'admin',
            u 'taskId': u '',
            u 'parentContent': u '!getEntries filter="{\\"categories\\":[\\"notes\\"]}"',
            u 'fileMetadata': None,
            u 'tags': None,
            u 'tagsRaw': None,
            u 'errorSource': u '',
            u 'entryTask': None,
            u 'roles': None,
            u 'created': u '2021-03-08T18:47:47.786120529Z',
            u 'IndicatorTimeline': None,
            u 'modified': u '2021-03-08T18:47:51.032485206Z',
            u 'times': 0,
            u 'investigationId': u '42646',
            u 'dbotCreatedBy': u 'admin',
            u 'playbookId': u '',
            u 'contentsSize': 14,
            u 'previousAllRead': False,
            u 'fileID': u ''
        },
        u 'ContentsFormat': u 'markdown',
        u 'Tags': None,
        u 'Brand': u 'Builtin',
        u 'HumanReadable': None,
        u 'ID': u '96@42646',
        u 'FileID': u '',
        u 'IgnoreAutoExtract': False,
        u 'IndicatorTimeline': None,
        u 'Evidence': False,
        u 'EntryContext': None,
        u 'Contents': u 'This is a note',
        u 'File': u '',
        u 'EvidenceID': u '',
        u 'FileMetadata': None,
        u 'ImportantEntryContext': None
    }
]
```

</details>

<details>

<summary>taskComplete command</summary>

Use this command to mark a playbook task as complete. For example, include `taskComplete` in a service-level agreement (SLA) breach script. This closes the task and lets the playbook continue. You can also add it as an issue-layout action button for a specific task.

| Argument         | Description                                                                                                                                                                                                                               |
| ---------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| id               | Specify the task ID or tag to complete.                                                                                                                                                                                                   |
| parentPlaybookID | Parent playbook task ID, limits task identification by tags to this sub-playbook only.                                                                                                                                                    |
| incdientId       | Incident ID this task belongs to. Defaults to the current issue.                                                                                                                                                                          |
| comment          | Task completion comment.                                                                                                                                                                                                                  |
| input            | Conditional task completion selection.                                                                                                                                                                                                    |
| allowSkipped     | Allow performing actions on skipped tasks (default is Yes).                                                                                                                                                                               |
| isAutoRun        | When set to `True`, the task is executed. Default is `False`. Relevant only for script/playbook tasks. When set to `False`, the task is completed immediately.                                                                            |
| args             | Set only if `isAutoRun=true`. Passing input arguments to the task script/playbook for execution. The args must be JSON format where the key is the name of the script/command/playbook argument name. Example: `{"ARG_NAME":"ARG_VALUE"}` |

</details>

<details>

<summary>reopenInvestigation command</summary>

Use this command to reopen a closed issue. Add `reopenInvestigation` as an issue-layout action button to reopen an issue and take an action, such as rerunning its playbook. You can also use it in a script loop to reopen multiple issues.

| Argument | Description                                                                |
| -------- | -------------------------------------------------------------------------- |
| id       | Which case to reopen. If no ID is provided, the current issue is reopened. |

</details>
