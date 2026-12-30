# Script commands

Path: Cortex Commands Guide > Script commands
Source: https://cortex-docs.paloaltonetworks.com/cortex-commands-guide/cortex-commands-guide/script-commands
Products: cortex-xsiam, cortex-xdr, cortex-cloud, cortex-cloud-runtime, cortex-cloud-posture, cortex-agentix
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

**Arguments**

| Argument Name | Description | Required |
| --- | --- | --- |
| script_names | A comma-separated list of the script names. | Optional |
| script_descriptions | A comma-separated list of the script descriptions. | Optional |
| created_by | A comma-separated list of the users who created the script. | Optional |
| limit | The maximum number of scripts returned to the War Room. Default is 50. | Optional |
| offset | Offset in the data set. Default is 0. | Optional |
| windows_supported | Choose to run the script on a Windows operating system. Possible values are: true, false. | Optional |
| linux_supported | Choose to run the script on a Linux operating system. Possible values are: true, false. | Optional |
| macos_supported | Choose to run the script on a Mac operating system. Possible values are: true, false. | Optional |
| is_high_risk | Choose if the script has a high-risk outcome. Possible values are: true, false. | Optional |

**Outputs**

**Core.Scripts.name** _string_

Name of the script.

**Core.Scripts.description** _string_

Description of the script.

**Core.Scripts.script_uid** _string_

Globally unique identifier of the script, used to identify the script when executing.

**Core.Scripts.modification_date** _number_

Timestamp (epoch ms) of when the script was last modified.

**Core.Scripts.created_by** _string_

Name of the user who created the script.

**Core.Scripts.windows_supported** _boolean_

Whether the script can run on a Windows operating system.

**Core.Scripts.linux_supported** _boolean_

Whether the script can run on a Linux operating system.

**Core.Scripts.macos_supported** _boolean_

Whether the script can run on a Mac operating system.

**Core.Scripts.is_high_risk** _boolean_

Whether the script has a high-risk outcome.

### getScriptCode

***

Gets the code of a specific script in the script library.

**Required licenses**

This command requires one of the following licenses:

* Cortex XSIAM Premium/Enterprise
* Cortex XDR (all licenses)
* Cloud Runtime Security

**Arguments**

| Argument Name | Description | Required |
| --- | --- | --- |
| script_uid | Unique identifier of the script, returned by the getScripts command. | Required |

**Outputs**

**Core.ScriptCode.code** _string_

The code of a specific script in the script library.

**Core.ScriptCode.script_uid** _string_

Unique identifier of the script.

### getScriptMetadata

***

Gets the full definition of a specific script in the scripts library.

**Required licenses**

This command requires one of the following licenses:

* Cortex XSIAM Premium/Enterprise
* Cortex XDR (all licenses)
* Cloud Runtime Security

**Arguments**

| Argument Name | Description | Required |
| --- | --- | --- |
| script_uid | Unique identifier of the script, returned by the getScripts command. | Required |

**Outputs**

**Core.ScriptMetadata.created_by** _string_

Name of the user who created the script.

**Core.ScriptMetadata.description** _string_

Script description.

**Core.ScriptMetadata.entry_point** _string_

Name of the entry point selected for the script. An empty string indicates the script defined as just run.

**Core.ScriptMetadata.is_high_risk** _boolean_

Whether the script has a high-risk outcome.

**Core.ScriptMetadata.linux_supported** _boolean_

Whether the script can run on a Linux operating system.

**Core.ScriptMetadata.macos_supported** _boolean_

Whether the script can run on a Mac operating system.

**Core.ScriptMetadata.modification_date** _number_

Timestamp (epoch ms) of when the script was last modified.

**Core.ScriptMetadata.name** _string_

Script name.

**Core.ScriptMetadata.script_id** _number_

Numeric script ID.

**Core.ScriptMetadata.script_input** _unknown_

Name and type for the specified entry point.

**Core.ScriptMetadata.script_output_dictionary_definitions.friendly_name** _string_

User-friendly name for the output field.

**Core.ScriptMetadata.script_output_dictionary_definitions.name** _string_

Programmatic name of the output field.

**Core.ScriptMetadata.script_output_dictionary_definitions.type** _string_

Data type of the output field.

**Core.ScriptMetadata.script_output_type** _string_

Type of the output.

**Core.ScriptMetadata.script_uid** _string_

Globally unique identifier of the script.

**Core.ScriptMetadata.windows_supported** _boolean_

Whether the script can run on a Windows operating system.

### getScriptExecutionResults

***

Retrieves the results of a script execution action.

**Required licenses**

This command requires one of the following licenses:

* Cortex XSIAM Premium/Enterprise
* Cortex XDR (all licenses)
* Cloud Runtime Security

**Arguments**

| Argument Name | Description | Required |
| --- | --- | --- |
| action_ids | A comma-separated list of the action IDs returned from the runScript / runSnippetCodeScript commands. | Required |

**Outputs**

**Core.ScriptResult.action_id** _number_

Action identifier of the script execution.

**Core.ScriptResult.endpoint_id** _string_

Endpoint identifier.

**Core.ScriptResult.endpoint_name** _string_

Endpoint hostname.

**Core.ScriptResult.endpoint_ip_address** _unknown_

Endpoint IP address(es).

**Core.ScriptResult.endpoint_status** _string_

Endpoint connectivity status.

**Core.ScriptResult.domain** _string_

Endpoint domain.

**Core.ScriptResult.execution_status** _string_

Per-endpoint script execution status.

**Core.ScriptResult.return_value** _unknown_

Script return value.

**Core.ScriptResult.standard_output** _string_

Script standard output.

**Core.ScriptResult.retrieved_files** _number_

Number of files retrieved from the endpoint.

**Core.ScriptResult.failed_files** _number_

Number of files that failed to be retrieved.

**Core.ScriptResult.retention_date** _unknown_

Result retention date.

**Core.ScriptResult.command** _string_

Dynamic command name.

**Core.ScriptResult.command_output** _unknown_

Dynamic command output.

### getScriptExecutionResultFiles

***

Retrieves the files retrieved from a specific endpoint after running a script. Returns a single zip file entry; no context output.

**Required licenses**

This command requires one of the following licenses:

* Cortex XSIAM Premium/Enterprise
* Cortex XDR (all licenses)
* Cloud Runtime Security

**Arguments**

| Argument Name | Description | Required |
| --- | --- | --- |
| action_id | The action ID retrieved from the runScript command. | Required |
| endpoint_id | The endpoint ID. To retrieve a list of endpoint IDs, run the getEndpoints command. | Required |

There are no outputs for this command.

### getScriptExecutionStatus

***

Retrieves the status of a script execution action.

**Required licenses**

This command requires one of the following licenses:

* Cortex XSIAM Premium/Enterprise
* Cortex XDR (all licenses)
* Cloud Runtime Security

**Arguments**

| Argument Name | Description | Required |
| --- | --- | --- |
| action_ids | A comma-separated list of the action IDs returned from the runScript / runSnippetCodeScript commands. | Required |

**Outputs**

**Core.ScriptStatus.action_id** _number_

Numeric action ID echoed from the request.

**Core.ScriptStatus.endpoints_canceled** _number_

Number of endpoints with canceled script executions.

**Core.ScriptStatus.endpoints_expired** _number_

Number of endpoints with expired script executions.

**Core.ScriptStatus.endpoints_failed** _number_

Number of endpoints with failed script executions.

**Core.ScriptStatus.endpoints_in_progress** _number_

Number of endpoints with in-progress script executions.

**Core.ScriptStatus.endpoints_pending** _number_

Number of endpoints with pending script executions.

**Core.ScriptStatus.endpoints_pending_abort** _number_

Number of endpoints whose script executions are pending abort.

**Core.ScriptStatus.endpoints_succeeded** _number_

Number of endpoints with succeeded script executions.

**Core.ScriptStatus.endpoints_timeout** _number_

Number of endpoints with timed-out script executions.

**Core.ScriptStatus.general_status** _string_

Overall status of the action across all endpoints.

### runScriptExecuteCommands

***

Executes shell commands (bash/native or PowerShell) on selected endpoints. Use command_type=powershell for Windows PowerShell commands. Results are returned in the Standard Output field.

> **Note:** ### Note
>
> **Note:** This is a polling command.

**Required licenses**

This command requires one of the following licenses:

* Cortex XSIAM Premium/Enterprise
* Cortex XDR (all licenses)
* Cloud Runtime Security

**Arguments**

| Argument Name | Description | Required |
| --- | --- | --- |
| endpoint_ids | A comma-separated list of endpoint IDs. Can be retrieved by running the core-get-endpoints command. | Optional |
| commands | A comma-separated list of shell commands to execute. | Optional |
| is_raw_command | Whether to pass the command as-is without splitting by commas. Possible values are: true, false. | Optional |
| command_type | The type of shell command. Possible values are: powershell, native. | Optional |
| timeout | The timeout in seconds for this execution. Default is 600. | Optional |
| case_id | Links the response action to the case that triggered it. | Optional |
| interval_in_seconds | Interval in seconds between each poll. | Optional |
| timeout_in_seconds | Polling timeout in seconds. | Optional |

**Outputs**

**Core.ScriptRun.action_id** _number_

The action ID of the script execution.

**Core.ScriptRun.endpoints_count** _number_

Number of endpoints the script was sent to.

### runScriptFileExists

***

Checks whether one or more files exist on selected endpoints. Results are returned in the Command Output field (true if exists, false if not found).

> **Note:** ### Note
>
> **Note:** This is a polling command.

**Required licenses**

This command requires one of the following licenses:

* Cortex XSIAM Premium/Enterprise
* Cortex XDR (all licenses)
* Cloud Runtime Security

**Arguments**

| Argument Name | Description | Required |
| --- | --- | --- |
| endpoint_ids | A comma-separated list of endpoint IDs. Can be retrieved by running the core-get-endpoints command. | Optional |
| file_path | A comma-separated list of file paths to check. | Optional |
| timeout | The timeout in seconds for this execution. Default is 600. | Optional |
| case_id | Links the response action to the case that triggered it. | Optional |
| interval_in_seconds | Interval in seconds between each poll. | Optional |
| timeout_in_seconds | Polling timeout in seconds. | Optional |

**Outputs**

**Core.ScriptRun.action_id** _number_

The action ID of the script execution.

**Core.ScriptRun.endpoints_count** _number_

Number of endpoints the script was sent to.

### runScriptDeleteFile

***

Deletes one or more files by path on selected endpoints. Results are returned in the Command Output field (true if deleted, false if not found).

> **Note:** ### Note
>
> **Note:** This is a polling command.

**Required licenses**

This command requires one of the following licenses:

* Cortex XSIAM Premium/Enterprise
* Cortex XDR (all licenses)
* Cloud Runtime Security

**Arguments**

| Argument Name | Description | Required |
| --- | --- | --- |
| endpoint_ids | A comma-separated list of endpoint IDs. Can be retrieved by running the core-get-endpoints command. | Optional |
| file_path | A comma-separated list of file paths to delete. | Optional |
| timeout | The timeout in seconds for this execution. Default is 600. | Optional |
| case_id | Links the response action to the case that triggered it. | Optional |
| interval_in_seconds | Interval in seconds between each poll. | Optional |
| timeout_in_seconds | Polling timeout in seconds. | Optional |

**Outputs**

**Core.ScriptRun.action_id** _number_

The action ID of the script execution.

**Core.ScriptRun.endpoints_count** _number_

Number of endpoints the script was sent to.

### runScriptKillProcess

***

Kills one or more running processes by name on selected endpoints. Results are returned in the Standard Output field (e.g., 'Processes with name X found: 1 killed: 1').

> **Note:** ### Note
>
> **Note:** This is a polling command.

**Required licenses**

This command requires one of the following licenses:

* Cortex XSIAM Premium/Enterprise
* Cortex XDR (all licenses)
* Cloud Runtime Security

**Arguments**

| Argument Name | Description | Required |
| --- | --- | --- |
| endpoint_ids | A comma-separated list of endpoint IDs. Can be retrieved by running the core-get-endpoints command. | Optional |
| process_name | A comma-separated list of process names to kill. | Optional |
| timeout | The timeout in seconds for this execution. Default is 600. | Optional |
| case_id | Links the response action to the case that triggered it. | Optional |
| interval_in_seconds | Interval in seconds between each poll. | Optional |
| timeout_in_seconds | Polling timeout in seconds. | Optional |

**Outputs**

**Core.ScriptRun.action_id** _number_

The action ID of the script execution.

**Core.ScriptRun.endpoints_count** _number_

Number of endpoints the script was sent to.

### runSnippetCodeScript

***

Executes arbitrary Python code on selected endpoints. Use this for quick ad-hoc Python execution without needing a pre-built script. Results are returned in the Command Output field.

> **Note:** ### Note
>
> **Note:** This is a polling command.

**Required licenses**

This command requires one of the following licenses:

* Cortex XSIAM Premium/Enterprise
* Cortex XDR (all licenses)
* Cloud Runtime Security

**Arguments**

| Argument Name | Description | Required |
| --- | --- | --- |
| endpoint_ids | A comma-separated list of endpoint IDs. Can be retrieved by running the core-get-endpoints command. | Optional |
| snippet_code | A snippet of Python script code to execute on the target endpoints. | Optional |
| case_id | Links the response action to the case that triggered it. | Optional |
| interval_in_seconds | Interval in seconds between each poll. | Optional |
| timeout_in_seconds | Polling timeout in seconds. | Optional |

**Outputs**

**Core.ScriptRun.action_id** _number_

The action ID of the script execution.

**Core.ScriptRun.endpoints_count** _number_

Number of endpoints the script was sent to.

### scriptRun

***

Runs any script from the XDR script library by UID with custom parameters. Use getScripts to find available scripts and their UIDs. Results vary by script and are returned in Standard Output or Command Output.

**Required licenses**

This command requires one of the following licenses:

* Cortex XSIAM Premium/Enterprise
* Cortex XDR (all licenses)
* Cloud Runtime Security

**Arguments**

| Argument Name | Description | Required |
| --- | --- | --- |
| endpoint_ids | A comma-separated list of endpoint IDs. Can be retrieved by running the core-get-endpoints command. | Required |
| script_uid | Unique identifier of the script. Can be retrieved by running the core-get-scripts command. | Required |
| parameters | Dictionary containing the parameter name as key and its value for this execution. | Optional |
| timeout | The timeout in seconds for this execution. Default is 600. | Optional |
| case_id | Links the response action to the case that triggered it. | Optional |
| polling_interval_in_seconds | Interval in seconds between each poll. Default is 10. | Optional |
| polling_timeout_in_seconds | Polling timeout in seconds. Default is 600. | Optional |

**Outputs**

**Core.ScriptResult.action_id** _number_

Action identifier of the script execution.

**Core.ScriptResult.endpoint_id** _string_

Endpoint identifier.

**Core.ScriptResult.endpoint_name** _string_

Endpoint hostname.

**Core.ScriptResult.endpoint_ip_address** _unknown_

Endpoint IP address(es).

**Core.ScriptResult.endpoint_status** _string_

Endpoint connectivity status.

**Core.ScriptResult.domain** _string_

Endpoint domain.

**Core.ScriptResult.execution_status** _string_

Per-endpoint script execution status.

**Core.ScriptResult.return_value** _unknown_

Script return value.

**Core.ScriptResult.standard_output** _string_

Script standard output.

**Core.ScriptResult.retrieved_files** _number_

Number of files retrieved from the endpoint.

**Core.ScriptResult.failed_files** _number_

Number of files that failed to be retrieved.

**Core.ScriptResult.retention_date** _unknown_

Result retention date.

**Core.ScriptResult.command** _string_

Dynamic command name.

**Core.ScriptResult.command_output** _unknown_

Dynamic command output.
