# Add context data to an issue

Path: Cortex XDR Documentation > Detect, investigate, and respond to threats > Investigate and respond to cases > Automation > Context data > Add context data to an issue
Source: https://cortex-docs.paloaltonetworks.com/cortex-xdr/detect-investigate-and-respond-to-threats/investigate-and-respond-to-cases/automation/context-data/add-context-data-to-an-issue
Products: cortex-xdr
Summary: Add context data to an issue for investigation and automation.
You can add keys and values to an issue's context data to be used in playbooks or other automations.

To add context data to an issue, run the `Set` command in CLI, in a script, or in a playbook task. The Set command enables you to set a value under a specific key. For more information about the Set command, see [Set](https://xsoar.pan.dev/docs/reference/scripts/set).

<details>

<summary>Use the CLI</summary>

Run the `!Set` command in the issue **War Room**.

1. Open an issue and select the **War Room** tab.
2.  Run the `!Set` command.

    Example 35. Example

    The following example adds the key and value `hello:world` to the issue context data.

    ```programlisting
    !set key="hello" value="world"
    ```

</details>

<details>

<summary>Use a script</summary>

In the JSON file, add `Set` to the `demisto.executeCommand` key.

The following example adds the key and value `hello:world` to the issue context data.

```programlisting
demisto.executeCommand("Set", {"key":"hello", "value":"world"})
```

</details>

<details>

<summary>Use a playbook</summary>

Use the `Set` script in a standard task.

Example: An issue's context data contains the following values:

```json
{  
   "Account":
    {
      "firstName": "Bob",
      "lastName": "Jones"
    }
}
```

For an automation, you need to use the full name value. You can use the `Set` script to add an new `fullName` value to the JSON:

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

</details>
