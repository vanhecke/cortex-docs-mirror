# Add context data to an issue
> Add keys and values to Cortex issue context data.
Applies to: XSIAM XDR CLOUD-PM CLOUD-RT AGENTIX
src: cortex-xsiam/configure-cortex-xsiam/automations/context-data/add-context-data-to-an-issue, cortex-xdr/detect-investigate-and-respond-to-threats/investigate-and-respond-to-cases/automation/context-data/add-context-data-to-an-issue, cortex-cloud-posture-management/cases-and-issues/investigation-and-response/automation/context-data/add-context-data-to-an-issue, cortex-cloud-runtime-security/cases-and-issues/investigation-and-response/automation/context-data/add-context-data-to-an-issue, cortex-agentix/configure-cortex-agentix/automations/context-data/add-context-data-to-an-issue

You can add keys and values to an issue's context data to be used in playbooks or other automations.

To add context data to an issue, run the `Set` command in CLI, in a script, or in a playbook task. The Set command enables you to set a value under a specific key. For more information about the Set command, see [Set](https://xsoar.pan.dev/docs/reference/scripts/set).

**Use the CLI**

Run the `!Set` command in the issue **War Room**.

1. Open an issue and select the **War Room** tab.
2.  Run the `!Set` command.

[only XDR CLOUD-PM CLOUD-RT]

    Example 35. Example

[/only]

    The following example adds the key and value `hello:world` to the issue context data.

    ```programlisting
    !set key="hello" value="world"
    ```

**Use a script**

In the JSON file, add `Set` to the `demisto.executeCommand` key.

The following example adds the key and value `hello:world` to the issue context data.

[only XSIAM AGENTIX]

```python
demisto.executeCommand("Set", {"key":"hello", "value":"world"})
```

[/only]

[only XDR CLOUD-PM CLOUD-RT]

```programlisting
demisto.executeCommand("Set", {"key":"hello", "value":"world"})
```

[/only]

**Use a playbook**

Use the `Set` script in a standard task.

[only XSIAM]

Example

An issue's context data contains the following values:

[/only]

[only XDR CLOUD-PM CLOUD-RT AGENTIX]

Example: An issue's context data contains the following values:

[/only]

```json
{   
   "Account":
    {
      "firstName": "Bob",
      "lastName": "Jones"
    }
}
```

For an automation, you need to use the full name value. You can use the `Set` script to add a new `fullName` value to the JSON:

[only CLOUD-PM CLOUD-RT]

[icon: addcontextdata]

[/only]

Result:

```json
{   
   "Account":
    {
      "firstName": "Bob",
      "fullName": "Bob Jones",
      "lastName": "Jones"
    }
}
```
