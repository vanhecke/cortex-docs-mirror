# Long Running Containers

Path: Cortex XSIAM Developer Guide > Cortex XSIAM Development Guide > Integrations and scripts > Advanced topics > Long Running Containers
Source: https://cortex-docs.paloaltonetworks.com/cortex-xsiam-developer-guide/cortex-xsiam-development-guide/integrations-and-scripts/advanced-topics/long-running-containers
Products: cortex-xsiam
Summary: Cortex XSIAM guidance for long-running integration containers.
Use long-running containers to run integration processes indefinitely. Long-running integrations must be written in Python.

### Enable the `longRunning` integration property

To make an integration long-running, enable `longRunning`:

[image: Integration settings showing the longRunning property]

The **Long running integration** parameter then appears in the instance configuration.

When you select this checkbox, the server starts a long-running container whenever the instance is enabled. Clearing the checkbox or disabling the instance stops the container. Long-running container names include **LongRunning**.

[image: Container name showing the LongRunning identifier]

### Integrations that run continuously by default

Some integrations are long-running by default. These integrations do not show the **Long running integration** checkbox. Examples include:

* Generic Export Indicators Service (EDL)
* Generic Webhook
* AWS SNS Listener
* TAXII2 Server
* TAXIIServer

For these integrations, the long-running behavior is inherent and cannot be modified.

These integrations can use **Single engine** or **No engine** mode. In single-engine mode, select an engine and specify the **Listen Port**. In no-engine mode, select **No engine**. The server automatically assigns an instance port.

### Implement a long-running integration command

When the container starts, it calls the dedicated `long-running-execution` command, similar to `fetch-incidents`. Implement this command in the integration code. The process must run continuously, such as in a `while True` loop.

### Interact with the Cortex XSIAM server

A long-running container does not run in an issue context. Use these dedicated functions to interact with the server:

| Function | Description |
| --- | --- |
| `addEntry` | Adds an entry to an incident War Room. See the [API reference](https://xsoar.pan.dev/docs/reference/api/demisto-class#addentry). |
| `createIncidents` | Creates incidents from provided JSON. See the [API reference](https://xsoar.pan.dev/docs/reference/api/demisto-class#createincidents). |
| `findUser` | Finds a Cortex XSIAM user by name or email. Use it when creating incidents. See the [API reference](https://xsoar.pan.dev/docs/reference/api/demisto-class#finduser). |
| `handleEntitlementForUser` | Adds an entry with entitlement to an investigation. See the [API reference](https://xsoar.pan.dev/docs/reference/api/demisto-class#handleentitlementforuser). |
| `updateModuleHealth` | Updates the instance status to show container state. See the [API reference](https://xsoar.pan.dev/docs/reference/api/demisto-class#updatemodulehealth). |
|  |  |
| `mirrorInvestigation` | For chat-based integrations, mirrors a Cortex XSIAM investigation to its chat module. |
| `directMessage` | For chat-based integrations, processes free text sent to the chat module. |

### Manage long-running container states

Use the integration context to store information and manage each container instance state. Use:

* `demisto.setIntegrationContext(context)`
* `demisto.getIntegrationContext()`.

The context is a dictionary such as `{'key': 'value'}`. Values must be strings. Convert complex objects to JSON before storing them.

Use `demisto.info(str)` and `demisto.error(str)` to log process states. These messages appear in the server log.

### Troubleshoot long-running containers

Use `updateModuleHealth`, `info`, and `error` to report and debug errors. Separate logic into functions so you can unit test it.

### Long-running container best practices

* Do not use `sys.exit()`. Use `return_error` instead.
* Catch and log all exceptions.
* Run in a continuous loop.

Use asynchronous code to run processes in parallel. See the **Slack v2** and **Microsoft Teams** integrations.

### Invoke long-running HTTP integrations

For details, see [Invoking long-running HTTP integrations through the server HTTPS endpoint](https://xsoar.pan.dev/docs/reference/articles/long-running-invoke).
