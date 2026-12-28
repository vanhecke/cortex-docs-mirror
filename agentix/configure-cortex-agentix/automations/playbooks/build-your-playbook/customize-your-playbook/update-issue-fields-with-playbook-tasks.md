---
description: Update issue fields with automated playbook tasks in Cortex AgentiX.
tags:
  - cortex-agentix
---

# Update issue fields with playbook tasks

During the investigation you can set and update issue fields using the setIssue script in a playbook task.

{% hint style="warning" %}
### Important

While the setIssue script includes most system fields, it does not support updating the **Assignee** field. If your playbook needs to assign an owner to an issue, replace the task executing the `setIssue` script with an integration command task using the `core-update-issue` command (found under the Cortex Core - Platform integration).You initially define issue fields after the planning stage, with mapping and classification for how the issues will be ingested from third-party integrations into Cortex AgentiX.
{% endhint %}

You initially define issue fields after the planning stage, with mapping and classification for how the issues will be ingested from third-party integrations into Cortex AgentiX.

{% hint style="info" %}
### Note

* The setIssue script includes all available fields; use the scroll bar to see all the fields.
* The `name` field has a limit of 600 characters. If there are more than 600 characters, you can shorten the `name` field to under 600 characters and then include the full information in a long text field such as the `description` field.
* There are many ﬁelds already available as part of the Common Type content pack. Before creating a new issue field, check if there is an existing ﬁeld that matches your needs.
{% endhint %}

For more information, see [Update issue fields](../../../../../detect-investigate-and-respond-to-threats/investigation-and-response/investigate-issues/issue-investigation-actions/update-issue-fields).
