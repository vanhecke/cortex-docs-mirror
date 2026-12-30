# Update issue fields with playbook tasks

Path: Cortex AgentiX Documentation > Configure Cortex AgentiX > Automations > Playbooks > Build your playbook > Customize your playbook > Update issue fields with playbook tasks
Source: https://cortex-docs.paloaltonetworks.com/cortex-agentix/configure-cortex-agentix/automations/playbooks/build-your-playbook/customize-your-playbook/update-issue-fields-with-playbook-tasks
Products: cortex-agentix
Summary: Update issue fields with automated playbook tasks in Cortex AgentiX.
During the investigation you can set and update issue fields using the setIssue script in a playbook task.

> **Warning:** ### Important
>
> **Warning:** While the setIssue script includes most system fields, it does not support updating the **Assignee** field. If your playbook needs to assign an owner to an issue, replace the task executing the `setIssue` script with an integration command task using the `core-update-issue` command (found under the Cortex Core - Platform integration).You initially define issue fields after the planning stage, with mapping and classification for how the issues will be ingested from third-party integrations into Cortex AgentiX.

You initially define issue fields after the planning stage, with mapping and classification for how the issues will be ingested from third-party integrations into Cortex AgentiX.

> **Note:** ### Note
>
> **Note:** * The setIssue script includes all available fields; use the scroll bar to see all the fields.
> * The `name` field has a limit of 600 characters. If there are more than 600 characters, you can shorten the `name` field to under 600 characters and then include the full information in a long text field such as the `description` field.
> **Note:** * There are many ﬁelds already available as part of the Common Type content pack. Before creating a new issue field, check if there is an existing ﬁeld that matches your needs.

For more information, see [Update issue fields](../../../../../detect-investigate-and-respond-to-threats/investigation-and-response/investigate-issues/issue-investigation-actions/update-issue-fields.md).
