---
tags:
  - cortex-xsiam
  - cortex-xdr
  - cortex-cloud
  - cortex-cloud-runtime
  - cortex-cloud-posture
  - cortex-agentix
---

# Script commands

* [getScripts](#getscripts)
* [getScriptCode](#getscriptcode)
* [getScriptMetadata](#getscriptmetadata)
* [getScriptExecutionResults](#getscriptexecutionresults)
* [getScriptExecutionResultFiles](#getscriptexecutionresultfiles)
* [getScriptExecutionStatus](#getscriptexecutionstatus)
* [runScriptExecuteCommands](#runscriptexecutecommands)
* [runScriptFileExists](#runscriptfileexists)
* [runScriptDeleteFile](#runscriptdeletefile)
* [runScriptKillProcess](#runscriptkillprocess)
* [runSnippetCodeScript](#runsnippetcodescript)
* [scriptRun](#scriptrun)

### getScripts

***

Gets a list of scripts available in the scripts library. If no arguments are provided, all available scripts are returned.

**Required licenses**

This command requires one of the following licenses:

* Cortex XSIAM Premium/Enterprise
* Cortex XDR (all licenses)
* Cloud Runtime Security

<details>

<summary>Arguments</summary>

| Argument Name        | Description                                                                               | Required |
| -------------------- | ----------------------------------------------------------------------------------------- | -------- |
| script\_names        | A comma-separated list of the script names.                                               | Optional |
| script\_descriptions | A comma-separated list of the script descriptions.                                        | Optional |
| created\_by          | A comma-separated list of the users who created the script.                               | Optional |
| limit                | The maximum number of scripts returned to the War Room. Default is 50.                    | Optional |
| offset               | Offset in the data set. Default is 0.                                                     | Optional |
| windows\_supported   | Choose to run the script on a Windows operating system. Possible values are: true, false. | Optional |
| linux\_supported     | Choose to run the script on a Linux operating system. Possible values are: true, false.   | Optional |
| macos\_supported     | Choose to run the script on a Mac operating system. Possible values are: true, false.     | Optional |
| is\_high\_risk       | Choose if the script has a high-risk outcome. Possible values are: true, false.           | Optional |

</details>

<details>

<summary>Outputs</summary>

**Core.Scripts.name** _string_

Name of the script.

**Core.Scripts.description** _string_

Description of the script.

**Core.Scripts.script\_uid** _string_

Globally unique identifier of the script, used to identify the script when executing.

**Core.Scripts.modification\_date** _number_

Timestamp (epoch ms) of when the script was last modified.

**Core.Scripts.created\_by** _string_

Name of the user who created the script.

**Core.Scripts.windows\_supported** _boolean_

Whether the script can run on a Windows operating system.

**Core.Scripts.linux\_supported** _boolean_

Whether the script can run on a Linux operating system.

**Core.Scripts.macos\_supported** _boolean_

Whether the script can run on a Mac operating system.

**Core.Scripts.is\_high\_risk** _boolean_

Whether the script has a high-risk outcome.

</details>

### getScriptCode

***

Gets the code of a specific script in the script library.

**Required licenses**

This command requires one of the following licenses:

* Cortex XSIAM Premium/Enterprise
* Cortex XDR (all licenses)
* Cloud Runtime Security

<details>

<summary>Arguments</summary>

| Argument Name | Description                                                          | Required |
| ------------- | -------------------------------------------------------------------- | -------- |
| script\_uid   | Unique identifier of the script, returned by the getScripts command. | Required |

</details>

<details>

<summary>Outputs</summary>

**Core.ScriptCode.code** _string_

The code of a specific script in the script library.

**Core.ScriptCode.script\_uid** _string_

Unique identifier of the script.

</details>

### getScriptMetadata

***

Gets the full definition of a specific script in the scripts library.

**Required licenses**

This command requires one of the following licenses:

* Cortex XSIAM Premium/Enterprise
* Cortex XDR (all licenses)
* Cloud Runtime Security

<details>

<summary>Arguments</summary>

| Argument Name | Description                                                          | Required |
| ------------- | -------------------------------------------------------------------- | -------- |
| script\_uid   | Unique identifier of the script, returned by the getScripts command. | Required |

</details>

<details>

<summary>Outputs</summary>

**Core.ScriptMetadata.created\_by** _string_

Name of the user who created the script.

**Core.ScriptMetadata.description** _string_

Script description.

**Core.ScriptMetadata.entry\_point** _string_

Name of the entry point selected for the script. An empty string indicates the script defined as just run.

**Core.ScriptMetadata.is\_high\_risk** _boolean_

Whether the script has a high-risk outcome.

**Core.ScriptMetadata.linux\_supported** _boolean_

Whether the script can run on a Linux operating system.

**Core.ScriptMetadata.macos\_supported** _boolean_

Whether the script can run on a Mac operating system.

**Core.ScriptMetadata.modification\_date** _number_

Timestamp (epoch ms) of when the script was last modified.

**Core.ScriptMetadata.name** _string_

Script name.

**Core.ScriptMetadata.script\_id** _number_

Numeric script ID.

**Core.ScriptMetadata.script\_input** _unknown_

Name and type for the specified entry point.

**Core.ScriptMetadata.script\_output\_dictionary\_definitions.friendly\_name** _string_

User-friendly name for the output field.

**Core.ScriptMetadata.script\_output\_dictionary\_definitions.name** _string_

Programmatic name of the output field.

**Core.ScriptMetadata.script\_output\_dictionary\_definitions.type** _string_

Data type of the output field.

**Core.ScriptMetadata.script\_output\_type** _string_

Type of the output.

**Core.ScriptMetadata.script\_uid** _string_

Globally unique identifier of the script.

**Core.ScriptMetadata.windows\_supported** _boolean_

Whether the script can run on a Windows operating system.

</details>

### getScriptExecutionResults

***

Retrieves the results of a script execution action.

**Required licenses**

This command requires one of the following licenses:

* Cortex XSIAM Premium/Enterprise
* Cortex XDR (all licenses)
* Cloud Runtime Security

<details>

<summary>Arguments</summary>

| Argument Name | Description                                                                                           | Required |
| ------------- | ----------------------------------------------------------------------------------------------------- | -------- |
| action\_ids   | A comma-separated list of the action IDs returned from the runScript / runSnippetCodeScript commands. | Required |

</details>

<details>

<summary>Outputs</summary>

**Core.ScriptResult.action\_id** _number_

Action identifier of the script execution.

**Core.ScriptResult.endpoint\_id** _string_

Endpoint identifier.

**Core.ScriptResult.endpoint\_name** _string_

Endpoint hostname.

**Core.ScriptResult.endpoint\_ip\_address** _unknown_

Endpoint IP address(es).

**Core.ScriptResult.endpoint\_status** _string_

Endpoint connectivity status.

**Core.ScriptResult.domain** _string_

Endpoint domain.

**Core.ScriptResult.execution\_status** _string_

Per-endpoint script execution status.

**Core.ScriptResult.return\_value** _unknown_

Script return value.

**Core.ScriptResult.standard\_output** _string_

Script standard output.

**Core.ScriptResult.retrieved\_files** _number_

Number of files retrieved from the endpoint.

**Core.ScriptResult.failed\_files** _number_

Number of files that failed to be retrieved.

**Core.ScriptResult.retention\_date** _unknown_

Result retention date.

**Core.ScriptResult.command** _string_

Dynamic command name.

**Core.ScriptResult.command\_output** _unknown_

Dynamic command output.

</details>

### getScriptExecutionResultFiles

***

Retrieves the files retrieved from a specific endpoint after running a script. Returns a single zip file entry; no context output.

**Required licenses**

This command requires one of the following licenses:

* Cortex XSIAM Premium/Enterprise
* Cortex XDR (all licenses)
* Cloud Runtime Security

<details>

<summary>Arguments</summary>

| Argument Name | Description                                                                        | Required |
| ------------- | ---------------------------------------------------------------------------------- | -------- |
| action\_id    | The action ID retrieved from the runScript command.                                | Required |
| endpoint\_id  | The endpoint ID. To retrieve a list of endpoint IDs, run the getEndpoints command. | Required |

</details>

There are no outputs for this command.

### getScriptExecutionStatus

***

Retrieves the status of a script execution action.

**Required licenses**

This command requires one of the following licenses:

* Cortex XSIAM Premium/Enterprise
* Cortex XDR (all licenses)
* Cloud Runtime Security

<details>

<summary>Arguments</summary>

| Argument Name | Description                                                                                           | Required |
| ------------- | ----------------------------------------------------------------------------------------------------- | -------- |
| action\_ids   | A comma-separated list of the action IDs returned from the runScript / runSnippetCodeScript commands. | Required |

</details>

<details>

<summary>Outputs</summary>

**Core.ScriptStatus.action\_id** _number_

Numeric action ID echoed from the request.

**Core.ScriptStatus.endpoints\_canceled** _number_

Number of endpoints with canceled script executions.

**Core.ScriptStatus.endpoints\_expired** _number_

Number of endpoints with expired script executions.

**Core.ScriptStatus.endpoints\_failed** _number_

Number of endpoints with failed script executions.

**Core.ScriptStatus.endpoints\_in\_progress** _number_

Number of endpoints with in-progress script executions.

**Core.ScriptStatus.endpoints\_pending** _number_

Number of endpoints with pending script executions.

**Core.ScriptStatus.endpoints\_pending\_abort** _number_

Number of endpoints whose script executions are pending abort.

**Core.ScriptStatus.endpoints\_succeeded** _number_

Number of endpoints with succeeded script executions.

**Core.ScriptStatus.endpoints\_timeout** _number_

Number of endpoints with timed-out script executions.

**Core.ScriptStatus.general\_status** _string_

Overall status of the action across all endpoints.

</details>

### runScriptExecuteCommands

***

Executes shell commands (bash/native or PowerShell) on selected endpoints. Use command\_type=powershell for Windows PowerShell commands. Results are returned in the Standard Output field.

{% hint style="info" %}
### Note

This is a polling command.
{% endhint %}

**Required licenses**

This command requires one of the following licenses:

* Cortex XSIAM Premium/Enterprise
* Cortex XDR (all licenses)
* Cloud Runtime Security

<details>

<summary>Arguments</summary>

| Argument Name         | Description                                                                                         | Required |
| --------------------- | --------------------------------------------------------------------------------------------------- | -------- |
| endpoint\_ids         | A comma-separated list of endpoint IDs. Can be retrieved by running the core-get-endpoints command. | Optional |
| commands              | A comma-separated list of shell commands to execute.                                                | Optional |
| is\_raw\_command      | Whether to pass the command as-is without splitting by commas. Possible values are: true, false.    | Optional |
| command\_type         | The type of shell command. Possible values are: powershell, native.                                 | Optional |
| timeout               | The timeout in seconds for this execution. Default is 600.                                          | Optional |
| case\_id              | Links the response action to the case that triggered it.                                            | Optional |
| interval\_in\_seconds | Interval in seconds between each poll.                                                              | Optional |
| timeout\_in\_seconds  | Polling timeout in seconds.                                                                         | Optional |

</details>

<details>

<summary>Outputs</summary>

**Core.ScriptRun.action\_id** _number_

The action ID of the script execution.

**Core.ScriptRun.endpoints\_count** _number_

Number of endpoints the script was sent to.

</details>

### runScriptFileExists

***

Checks whether one or more files exist on selected endpoints. Results are returned in the Command Output field (true if exists, false if not found).

{% hint style="info" %}
### Note

This is a polling command.
{% endhint %}

**Required licenses**

This command requires one of the following licenses:

* Cortex XSIAM Premium/Enterprise
* Cortex XDR (all licenses)
* Cloud Runtime Security

<details>

<summary>Arguments</summary>

| Argument Name         | Description                                                                                         | Required |
| --------------------- | --------------------------------------------------------------------------------------------------- | -------- |
| endpoint\_ids         | A comma-separated list of endpoint IDs. Can be retrieved by running the core-get-endpoints command. | Optional |
| file\_path            | A comma-separated list of file paths to check.                                                      | Optional |
| timeout               | The timeout in seconds for this execution. Default is 600.                                          | Optional |
| case\_id              | Links the response action to the case that triggered it.                                            | Optional |
| interval\_in\_seconds | Interval in seconds between each poll.                                                              | Optional |
| timeout\_in\_seconds  | Polling timeout in seconds.                                                                         | Optional |

</details>

<details>

<summary>Outputs</summary>

**Core.ScriptRun.action\_id** _number_

The action ID of the script execution.

**Core.ScriptRun.endpoints\_count** _number_

Number of endpoints the script was sent to.

</details>

### runScriptDeleteFile

***

Deletes one or more files by path on selected endpoints. Results are returned in the Command Output field (true if deleted, false if not found).

{% hint style="info" %}
### Note

This is a polling command.
{% endhint %}

**Required licenses**

This command requires one of the following licenses:

* Cortex XSIAM Premium/Enterprise
* Cortex XDR (all licenses)
* Cloud Runtime Security

<details>

<summary>Arguments</summary>

| Argument Name         | Description                                                                                         | Required |
| --------------------- | --------------------------------------------------------------------------------------------------- | -------- |
| endpoint\_ids         | A comma-separated list of endpoint IDs. Can be retrieved by running the core-get-endpoints command. | Optional |
| file\_path            | A comma-separated list of file paths to delete.                                                     | Optional |
| timeout               | The timeout in seconds for this execution. Default is 600.                                          | Optional |
| case\_id              | Links the response action to the case that triggered it.                                            | Optional |
| interval\_in\_seconds | Interval in seconds between each poll.                                                              | Optional |
| timeout\_in\_seconds  | Polling timeout in seconds.                                                                         | Optional |

</details>

<details>

<summary>Outputs</summary>

**Core.ScriptRun.action\_id** _number_

The action ID of the script execution.

**Core.ScriptRun.endpoints\_count** _number_

Number of endpoints the script was sent to.

</details>

### runScriptKillProcess

***

Kills one or more running processes by name on selected endpoints. Results are returned in the Standard Output field (e.g., 'Processes with name X found: 1 killed: 1').

{% hint style="info" %}
### Note

This is a polling command.
{% endhint %}

**Required licenses**

This command requires one of the following licenses:

* Cortex XSIAM Premium/Enterprise
* Cortex XDR (all licenses)
* Cloud Runtime Security

<details>

<summary>Arguments</summary>

| Argument Name         | Description                                                                                         | Required |
| --------------------- | --------------------------------------------------------------------------------------------------- | -------- |
| endpoint\_ids         | A comma-separated list of endpoint IDs. Can be retrieved by running the core-get-endpoints command. | Optional |
| process\_name         | A comma-separated list of process names to kill.                                                    | Optional |
| timeout               | The timeout in seconds for this execution. Default is 600.                                          | Optional |
| case\_id              | Links the response action to the case that triggered it.                                            | Optional |
| interval\_in\_seconds | Interval in seconds between each poll.                                                              | Optional |
| timeout\_in\_seconds  | Polling timeout in seconds.                                                                         | Optional |

</details>

<details>

<summary>Outputs</summary>

**Core.ScriptRun.action\_id** _number_

The action ID of the script execution.

**Core.ScriptRun.endpoints\_count** _number_

Number of endpoints the script was sent to.

</details>

### runSnippetCodeScript

***

Executes arbitrary Python code on selected endpoints. Use this for quick ad-hoc Python execution without needing a pre-built script. Results are returned in the Command Output field.

{% hint style="info" %}
### Note

This is a polling command.
{% endhint %}

**Required licenses**

This command requires one of the following licenses:

* Cortex XSIAM Premium/Enterprise
* Cortex XDR (all licenses)
* Cloud Runtime Security

<details>

<summary>Arguments</summary>

| Argument Name         | Description                                                                                         | Required |
| --------------------- | --------------------------------------------------------------------------------------------------- | -------- |
| endpoint\_ids         | A comma-separated list of endpoint IDs. Can be retrieved by running the core-get-endpoints command. | Optional |
| snippet\_code         | A snippet of Python script code to execute on the target endpoints.                                 | Optional |
| case\_id              | Links the response action to the case that triggered it.                                            | Optional |
| interval\_in\_seconds | Interval in seconds between each poll.                                                              | Optional |
| timeout\_in\_seconds  | Polling timeout in seconds.                                                                         | Optional |

</details>

<details>

<summary>Outputs</summary>

**Core.ScriptRun.action\_id** _number_

The action ID of the script execution.

**Core.ScriptRun.endpoints\_count** _number_

Number of endpoints the script was sent to.

</details>

### scriptRun

***

Runs any script from the XDR script library by UID with custom parameters. Use getScripts to find available scripts and their UIDs. Results vary by script and are returned in Standard Output or Command Output.

**Required licenses**

This command requires one of the following licenses:

* Cortex XSIAM Premium/Enterprise
* Cortex XDR (all licenses)
* Cloud Runtime Security

<details>

<summary>Arguments</summary>

| Argument Name                  | Description                                                                                         | Required |
| ------------------------------ | --------------------------------------------------------------------------------------------------- | -------- |
| endpoint\_ids                  | A comma-separated list of endpoint IDs. Can be retrieved by running the core-get-endpoints command. | Required |
| script\_uid                    | Unique identifier of the script. Can be retrieved by running the core-get-scripts command.          | Required |
| parameters                     | Dictionary containing the parameter name as key and its value for this execution.                   | Optional |
| timeout                        | The timeout in seconds for this execution. Default is 600.                                          | Optional |
| case\_id                       | Links the response action to the case that triggered it.                                            | Optional |
| polling\_interval\_in\_seconds | Interval in seconds between each poll. Default is 10.                                               | Optional |
| polling\_timeout\_in\_seconds  | Polling timeout in seconds. Default is 600.                                                         | Optional |

</details>

<details>

<summary>Outputs</summary>

**Core.ScriptResult.action\_id** _number_

Action identifier of the script execution.

**Core.ScriptResult.endpoint\_id** _string_

Endpoint identifier.

**Core.ScriptResult.endpoint\_name** _string_

Endpoint hostname.

**Core.ScriptResult.endpoint\_ip\_address** _unknown_

Endpoint IP address(es).

**Core.ScriptResult.endpoint\_status** _string_

Endpoint connectivity status.

**Core.ScriptResult.domain** _string_

Endpoint domain.

**Core.ScriptResult.execution\_status** _string_

Per-endpoint script execution status.

**Core.ScriptResult.return\_value** _unknown_

Script return value.

**Core.ScriptResult.standard\_output** _string_

Script standard output.

**Core.ScriptResult.retrieved\_files** _number_

Number of files retrieved from the endpoint.

**Core.ScriptResult.failed\_files** _number_

Number of files that failed to be retrieved.

**Core.ScriptResult.retention\_date** _unknown_

Result retention date.

**Core.ScriptResult.command** _string_

Dynamic command name.

**Core.ScriptResult.command\_output** _unknown_

Dynamic command output.

</details>
