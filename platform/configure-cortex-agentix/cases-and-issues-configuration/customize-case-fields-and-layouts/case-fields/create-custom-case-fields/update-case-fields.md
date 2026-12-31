# Update case fields
> Update Cortex AgentiX case fields with CLI commands, scripts, and playbooks.
Applies to: AGENTIX
Other versions: XSIAM `../../../../../configure-cortex-xsiam/customize-cases-and-issues/customize-case-fields-and-layouts/case-fields/update-case-fields.md`
src: cortex-agentix/configure-cortex-agentix/cases-and-issues-configuration/customize-case-fields-and-layouts/case-fields/create-custom-case-fields/update-case-fields

Sometimes you need to update case fields based on a change in an issue. For example, after starting an investigation an analyst might want to change the name of a case, star a case, or change the status of a case.

You can update the following case fields through a playbook, script, or command:

* `manual_severity`
* `starred`
* `assigned_user_email`
* `status`
* `score`
* `incident_name`
* `description`

The following sections explain how to update case fields by running a command in the CLI, and running a script, and running a playbook.

### Update Cortex AgentiX case fields from the CLI

Run the `!setParentIncidentFields` command in the issue or case **War Room**.

When you start typing the CLI provides the available options. If you select an enum field the CLI provides the available values.

Examples

*   To change the name of the case to `Malware`, run

    ```programlisting
    !setParentIncidentFields incident_name=Malware
    ```
*   To change the name of the case to `Malware` and star the case, run

    ```programlisting
    !setParentIncidentFields incident_name=Malware starred=true
    ```

### Update Cortex AgentiX case fields with a script

When a script runs in an issue, the data from the script is added to the issue context data and the issue fields. If you want to update case fields, in a Json file, add the `setParentIncidentFields` to the `demisto.executeCommand` function.

Example

To update the case status to `resolved`, run

```programlisting
demisto.executeCommand("setParentIncidentFields", {"status":"resolved_other"})
```

**Note:**
Ensure that you have the required RBAC permission to write scripts.

### Update Cortex AgentiX case fields with a playbook

When running a playbook, by default the data is added to the issue context data and issue fields. You can additionally add this data to case context data and case fields by configuring tasks in a playbook.

The following example explains how to add tasks to a playbook that update the case fields to star a case, and add the key `starred: true` to the case context data.

1. Add the following tasks to a new or existing playbook.
   1.  Create a Conditional task to check whether the parent incident fields are starred using the `${parentIncidentFields.starred}` key.

       [icon: parent incident task]
   2.  Create a standard task using the `setParentIncidentFields` script to update the **starred** field.

       [icon: parent incident task2]
   3.  Create a standard task to print the value to the **War Room**.

       [icon: parent incident task3]
2.  Run the playbook.

    In the case context data, you can see the key `starred: true`. If running in an issue or a case, after refreshing the case, the case is now starred.
