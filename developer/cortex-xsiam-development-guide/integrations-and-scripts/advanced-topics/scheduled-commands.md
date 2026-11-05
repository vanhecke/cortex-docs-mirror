---
description: Cortex XSIAM guidance for scheduling commands in playbook tasks.
---

# Scheduled Commands

A command can schedule another command to run later. In playbook tasks, the task does not move on until all scheduled commands finish and no future execution remains. A waiting playbook does not use a worker. Workers are used only when commands run.

Use scheduled commands for polling when a command cannot return a complete result in one execution. For example, a remote process may still be running. Schedule another execution to retrieve the complete result when it is available. For an example, see [Cortex XDRIR Endpoint Isolation](https://xsoar.pan.dev/docs/reference/integrations/cortex-xdr---ir#xdr-endpoint-isolate).

### Scheduled command YAML prerequisites

* **Integration:** Add `polling: true` under the command root in the integration YAML file.
* **Script:** Add `polling: true` at the root of the script YAML file.

### Use the `polling_function` decorator

Use the `polling_function` decorator to avoid implementing much of the polling logic yourself.

All functions implementing this decorator must always return a `PollResult` object.

{% hint style="info" %}
Args must be the first parameter in the function definition and call.
{% endhint %}

#### `polling_function` decorator example

The following example polls `client.call_api`. A successful API response returns results in a `PollResult` object. Otherwise, `should_not_keep_polling` determines the value of `continue_to_poll`. You can pass a Boolean or predicate to `continue_to_poll`.

```python
@polling_function('cs-falcon-sandbox-result')
def some_polling_command(args: Dict[str, Any], client: Client):
    key = get_api_id(args)
    api_response = client.call_api()
    successful_response = api_response.status_code == 200

    if successful_response:
        success_return = show_successful_response()
        return PollResult(success_return)

    else:
        error_response = CommandResults(raw_response=report_response,
                                        readable_output='API returned an error',
                                        entry_type=entryTypes['error'])

        return PollResult(continue_to_poll=lambda: not should_not_keep_polling(client, key), response=error_response)
```

#### `polling_function` decorator arguments

| Arg                    | Type | Description                                                               | Default           |
| ---------------------- | ---- | ------------------------------------------------------------------------- | ----------------- |
| name                   | str  | The name of the command.                                                  | Not applicable    |
| interval               | int  | How many seconds until the next run.                                      | 30                |
| timeout                | int  | How long to poll until timeout.                                           | 600               |
| poll\_message          | str  | The message to display in the war room while polling.                     | Fetching Results: |
| polling\_arg\_name     | str  | The name of the argument to indicate polling should be done.              | polling           |
| requires\_polling\_arg | bool | Whether a polling argument should be expected as one of the demisto args. | True              |

### PollResult class

| Arg                  | Type                    | Description                                                                                                                                                                                                                                                                                                                                                                                                   |
| -------------------- | ----------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| response             | any                     | The response of the command in the event of success, or in case of failure but Polling is false.                                                                                                                                                                                                                                                                                                              |
| continue\_to\_poll   | union \[bool, Callable] | Whether to return a `ScheduledCommand` to the server to keep polling.                                                                                                                                                                                                                                                                                                                                         |
| args\_for\_next\_run | dict                    | <p>The arguments to use in the next iteration. Will use the input args in case of <code>None</code>.</p><div data-gb-custom-block data-tag="hint" data-style="info" class="hint hint-info"><p><strong>Note</strong></p><p>If you are using this argument, you must add it to the YAML file with the attribute "hidden: true", so that the polling command recognizes the argument for the next run.</p></div> |
| partial\_result      | CommandResults          | `CommandResults` to return, even though we will poll again.                                                                                                                                                                                                                                                                                                                                                   |

{% hint style="info" %}
To ignore scheduled War Room entries, add `hide_polling_output` as a Boolean argument to the command in the YAML file. For an example, see the [cs-falcon-sandbox-scan](https://github.com/demisto/content/blob/849fee1dfe10907158e5c307dd367284accee2a0/Packs/CrowdStrikeFalconSandbox/Integrations/CrowdStrikeFalconSandboxV2/CrowdStrikeFalconSandboxV2.yml#L65) command.
{% endhint %}

### Advanced scheduled command example

This example submits a URL for analysis, then polls for its result. Implement this flow as two commands: `submit` and `find`. The `find` command polls independently and remains useful without `submit`. Run `submit` once, then poll `get_result` until it returns a response. The `submit-file` command then calls `find-url`.

```python
@polling_function('find-url')
def find_url_command(args: Dict[str, Any], client: Client):
    api_response = client.call_api(args.get('url')
    successful_response = api_response.status_code == 200

    if successful_response:
        success_return = show_successful_response(api_response)
        return PollResult(success_return)

    else:
        error_response = CommandResults(raw_response=report_response,
                                        readable_output='API returned an error',
                                        entry_type=entryTypes['error'])

        return PollResult(continue_to_poll=True, response=error_response)
        
def submit_url_command(args: Dict[str, Any], client: Client):
    client.submit_url(args.get('url))
    return find_url_command(args, client)
```

### ScheduledCommand class

For polling scenarios that the `polling_function` decorator does not cover, use `ScheduledCommand`. This optional class provides more control and schedules commands through command results.

| Arg                             | Type | Description                                                                                                                                                                                 |
| ------------------------------- | ---- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| command                         | str  | The command that runs after `next_run_in_seconds` has passed.                                                                                                                               |
| next\_run\_in\_seconds          | int  | <p>How long to wait before executing the command.</p><p>The interval between each run is determined by <code>next_run_in_seconds</code>, however it will never be less than 10 seconds.</p> |
| args (optional)                 | dict | Arguments to use when executing the command.                                                                                                                                                |
| timeout\_in\_seconds (optional) | int  | Number of seconds until the polling sequence timeouts.                                                                                                                                      |

When you provide a `ScheduledCommand` to `CommandResults`, it becomes a **schedule result**. The command runs after the `next_run_in_seconds` delay. It can return another **schedule result** to schedule the next execution.

The schedule sequence completes in one of these situations:

* **Done:** The integration stops returning a schedule result. Otherwise, the sequence continues.
* **Error:** A command in the sequence returns an error result.
* **Timeout:** The timeout is reached. Cortex XSIAM returns the timeout error entry automatically.

### Polling scripts and ScheduledCommand

When a script with `polling: true` runs again because work remains, such as `items_remaining > 0`, it ignores new arguments. It instead uses the original arguments from the first execution in that polling sequence.

This behavior supports repeated checks of one long-running task with the same parameters. To pass new information or manage task stages, store the data in incident context. The script can then access and update that data throughout the polling sequence.

### Hide scheduled War Room entries

You can prevent empty `Scheduled Entries` from appearing in the War Room. This applies only after the first entry. The first entry must provide context for the expected final result. Later entries can remain empty until a non-scheduled result is returned.

Avoid War Room output until the final result is available. The schedule icon provides scheduling context in its tooltip. To suppress War Room entries when using `ScheduledCommand`, return a `CommandResults` object containing only `scheduled_command`.

For example: `return_results(CommandResults(scheduled_command=scheduled_command))`

#### Polling script ScheduledCommand example

In the following example, a status other than `complete` returns a result with `scheduled_command`. After `interval_in_seconds` seconds, which defaults to 60, the result schedules another poll for the search status and result. This continues until the status is complete.

```python
def run_polling_command(args: dict, cmd: str, search_function: Callable, results_function: Callable):
    interval_in_secs = int(args.get('interval_in_seconds', 60))
    if 'af_cookie' not in args:
        # create new search
        command_results = search_function(args)
        outputs = command_results.outputs
        af_cookie = outputs.get('AFCookie')
        if outputs.get('Status') != 'complete':
            polling_args = {
                'af_cookie': af_cookie,
                'interval_in_seconds': interval_in_secs,
                'polling': True,
                **args
            }
            scheduled_command = ScheduledCommand(
                command=cmd,
                next_run_in_seconds=interval_in_secs,
                args=polling_args,
                timeout_in_seconds=600)
            command_results.scheduled_command = scheduled_command
            return command_results
        else:
            # continue to look for search results
            args['af_cookie'] = af_cookie
    # get search status
    command_results, status = results_function(args)
    if status != 'complete':
        # schedule next poll
        polling_args = {
            'af_cookie': args.get('af_cookie'),
            'interval_in_seconds': interval_in_secs,
            'polling': True,
            **args
        }
        scheduled_command = ScheduledCommand(
            command=cmd,
            next_run_in_seconds=interval_in_secs,
            args=polling_args,
            timeout_in_seconds=600)

        # result with scheduled_command only - no update to the war room
        command_results = CommandResults(scheduled_command=scheduled_command)
    return command_results
```

### Use scheduled commands with `demisto.executeCommand`

When you use `demisto.executeCommand()`, a command or script that returns a **schedule result** does not schedule an execution. Its result still contains the schedule metadata.

Create a new result with `ScheduledCommand` to schedule a future script execution.

You can also extract schedule metadata to schedule the future script execution. The fields are `PollingCommand`, `NextRun`, `Timeout`, and `PollingArgs`. For more information, see `return_results` in [Python code conventions](../developing/python-code-conventions).

#### `demisto.executeCommand` example

The `autofocus-search-samples` command can return a **schedule result** when its fields include `Metadata.polling` , and its `Contents` includes `af_cookie`. Otherwise, it returns a non-scheduled result. The `AutoFocusSearchScript` wrapper can handle both results as follows.

```python
args = demisto.args()
samples_result = demisto.executeCommand('autofocus-search-samples', **args)
script_results = []
if samples_result and not isError(samples_result[0]):
    if demisto.get(samples_result[0], 'Metadata.polling'):  # result has polling metadata
        # extract the af_cookie from the results
        af_cookie = demisto.get(samples_result[0], 'Contents.AFCookie')
        if not af_cookie:
            raise ValueError('af_cookie is missing from schedule result.')
        schedule_args = {
            'af_cookie': af_cookie,
            'polling': True
        }
        schedule_command = 'AutoFocusSearchScript'
        # take the timeout and next_run from the polling fields
        schedule_timeout = demisto.get(samples_result[0], 'Timeout')
        schedule_next_run = demisto.get(samples_result[0], 'NextRun')
        scheduled_command = ScheduledCommand(
            command=schedule_command,
            next_run_in_seconds=int(schedule_next_run),
            args=schedule_args,
            timeout_in_seconds=int(schedule_timeout)
        )
        readable_output = "Autofocus search created successfully."
        script_results.append(CommandResults(
            readable_output=readable_output,
            scheduled_command=scheduled_command
        ))
    else:
        readable_output = "Autofocus search is done, see result below."
        script_results.append(CommandResults(readable_output=readable_output))
        script_results.extend(samples_result)
return_results(script_results)
```
