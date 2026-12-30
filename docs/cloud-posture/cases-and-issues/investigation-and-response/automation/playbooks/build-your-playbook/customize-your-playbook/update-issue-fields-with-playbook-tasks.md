# Update issue fields with playbook tasks

Path: Cortex Cloud Posture Management > Cases and issues > Investigation and response > Automation > Playbooks > Build your playbook > Customize your playbook > Update issue fields with playbook tasks
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-posture-management/cases-and-issues/investigation-and-response/automation/playbooks/build-your-playbook/customize-your-playbook/update-issue-fields-with-playbook-tasks
Products: cortex-cloud-posture, cortex-cloud
Summary: Update issue fields with playbook tasks.
During the investigation, you can set and update issue fields using the setIssue script in a playbook task.

> **Warning:** ### Important
>
> **Warning:** While the setIssue script includes most system fields, it does not support updating the **Assignee** field. If your playbook needs to assign an owner to an issue, replace the task executing the `setIssue` script with an integration command task using the `core-update-issue` command (found under the Cortex Core - Platform integration).You initially define issue fields after the planning stage, with mapping and classification for how the issues will be ingested from third-party integrations into Cortex Cloud.

* Use the scroll bar to see all available fields for the setIssue script.
* The `name` field has a limit of 600 characters. If there are more than 600 characters, you can shorten the `name` field to under 600 characters and then include the full information in a long text field such as the `description` field.

For more information, see [Update issue fields](../../../../investigate-issues/issue-investigation-actions/update-issue-fields.md).
