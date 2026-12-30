# Add context data to a case

Path: Cortex AgentiX Documentation > Configure Cortex AgentiX > Automations > Context data > Add context data to a case
Source: https://cortex-docs.paloaltonetworks.com/cortex-agentix/configure-cortex-agentix/automations/context-data/add-context-data-to-a-case
Products: cortex-agentix
Summary: Add context data to cases for automation workflows in Cortex AgentiX.
You can add keys and values to a case's context data to be used in playbooks or other automations. By default, context data is added to cases only. To run automations on a case, add context data to the case from its related issues.

To add context data to a case, run the `setParentIncidentContext` command in the CLI, in a script, or in a playbook task.

<details>

<summary>Use the CLI</summary>

Run the `!setParentIncidentContext` command in the issue **War Room** or the **Case War Room**.

> **Note:** If you run the command in the issue **War Room**, the data is added to the following places:
>
> **Note:** * The case context data.
> * The issue context data under the case tab.
>
> **Note:** If you run the command in the **Case War Room**, the data is added to the case context data only.

Run the command in the issue War Room

1. Open an issue and select the **War Room** tab.
2.  Run the `!setParentIncidentContext` command.

    The following example adds the key and value `hello:world` to the case and issue context data.

    ```programlisting
    !setParentIncidentContext key="hello" value="world"
    ```

Run the command in the case War Room

1. Open a case and switch to the **Detailed view**.
2. Select the **Case War Room** tab.
3.  Run the `!setParentIncidentContext` command.

    The following example adds the key and value `hello:world` to the case context data.

    ```programlisting
    !setParentIncidentContext key="hello" value="world"
    ```

</details>

<details>

<summary>Use a script</summary>

In any script that runs in an issue, the data is written to the issue context data. If you want to add the data to the case context from your script, run the `setParentIncidentContext` using the `demisto.executeCommand` key, as follows:

`demisto.executeCommand("setParentIncidentContext", {"key":"<key>", "value":"<value>"})`

The following example creates a new key name `AuditID` with a `90210` value to your script.

```python
demisto.executeCommand("setParentIncidentContext", {"key":"AuditID", "value":"90210"})
```

</details>

**Use a playbook**

When a playbook runs, the playbook data is written to the issue context data. To write the data to the parent case context data, use the `setParentIncidentContext` script in a standard task.

The following example adds the TicketID to the case context. To see a full use case that includes this standard task, see [Use context data in a playbook](use-context-data-in-a-playbook.md).
