---
description: Use context data in playbook tasks.
tags:
  - cortex-cloud
  - cortex-cloud-runtime
---

# Use context data in a playbook

You can use context data (from an issue or case) in playbooks, and you can use playbook tasks to update context data. You can:

* Use the information stored in the issue context data as task inputs and outputs in a playbook.
  *   To access data that is stored in the issue context data, use the keyword `issue`.

      Example 43.

      To access a the `status` value in the issue context data, use the following syntax:

      ```programlisting
      ${issue.status}
      ```
  *   To access data that is stored in the parent case context data, use the keyword `parentIncidentContext`.

      Example 44.

      To access the `hostname` value in the case context data, use the following syntax:

      ```programlisting
      ${parentIncidentContext.hostname}
      ```
*   Set a breakpoint in a playbook that reviews context data after a specific task.

    This is available when using the debugger. As context data may be updated during a playbook run, setting a breakpoint enables you to pause the playbook execution, review the context data, and take action if necessary. Breakpoints can be useful when designing and troubleshooting playbooks. For more information, see [Test your playbook](../../playbooks/build-your-playbook/test-your-playbook#set-a-breakpoint).
*   Add a task that writes playbook data to the case context.

    When you add data to the case context, you can use this data to run playbooks on any of the issues that are included in the case.

    To write playbook data to the case context, use the `setParentIncidentContext` script in a standard task. For more information, see [Add context data to a case](add-context-data-to-a-case).

    <div data-gb-custom-block data-tag="hint" data-style="warning" class="hint hint-warning"><h3>Caution</h3><p>Users with Trigger Playbook permissions on a given issue may still be able to modify the parent case via commands and scripts, even without full access to the case.</p></div>

For more information about playbooks, see [Playbooks overview](../playbooks/playbooks-overview).

**Context data in sub-playbooks**

By default, the context data for sub-playbooks is stored in a separate context key. Consider the following information:

* When a task in a main playbook accesses context data, it does not have direct access to sub-playbook data.
* When a task in a sub-playbook accesses context data, it does not have direct access to the main playbook data.
* If the sub-playbook has been configured to share globally, the sub-playbook context data is available to the main playbook and vice versa.

**Use case: Use context data in a Jira ticketing system**

In this use case, a Jira ticketing system is used to manage issues and reduce duplicate tickets.

**Issue:** When an action is taken on an endpoint, some cases contain multiple issues for the same endpoint. If each issue runs a playbook on the same endpoint, duplicate tickets are created for each case.

**Solution:** This playbook checks existing endpoints and Case IDs and decides whether to create a new ticket or to add the data to an existing ticket, and therefore, reduces duplicate tickets in the case.\
![](https://1003524119-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FmxWuY3s7AUvWfzCV9p1A%2Fuploads%2Fgit-blob-69c00f0205c2bdabd6a53516d136812b2adb19aa%2Fimage%20\(23\).png?alt=media)

The playbook flow is described in the following steps:

1. After checking that the Jira v3 integration is enabled, in this task the playbook adds the `EndpointFromAlerts` key to the case context by retrieving the `alert.hostname` and using the `setParentIncidentContext` script\
   ![](https://1003524119-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FmxWuY3s7AUvWfzCV9p1A%2Fuploads%2Fgit-blob-1a3dccc2b2403e6f9d9a7415ff726a60353b472c%2Fimage%20\(24\).png?alt=media)
2. In this task, the playbook checks if there is an open ticket for the case by retrieving the `parentIncidentContext.TicketID`\
   ![](https://1003524119-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FmxWuY3s7AUvWfzCV9p1A%2Fuploads%2Fgit-blob-5517c8652c7085ec3139fe7077a56d6ca90dde50%2Fimage%20\(25\).png?alt=media)
3. If there is no open ticket, a new ticket is created in Jira and the TicketID is added to the case context.\
   ![](https://1003524119-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FmxWuY3s7AUvWfzCV9p1A%2Fuploads%2Fgit-blob-6dd6588ac5ba26ced903580a811e205dd910b005%2Fimage%20\(26\).png?alt=media)
4. If there is an open ticket, this task checks whether there is an open ticket for the endpoint by comparing the `alert.hostname` (issue endpoint) to the `parentIncidentContent.EndpointFromAlerts` key\
   ![](https://1003524119-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FmxWuY3s7AUvWfzCV9p1A%2Fuploads%2Fgit-blob-4d2d507c3b0c3fdbdbb0ce3d301729cca650a473%2Fimage%20\(27\).png?alt=media)
5.  After retrieving the `alert.hostname` in the `parentIncidentContext.EndpointFromAlerts` context, if there is no open ticket for the endpoint, the playbook updates the Jira ticket for the case.

    In this example, you can see that the `EndpointFromAlerts` and `TicketID` has been added to the case context data\
    ![](https://1003524119-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FmxWuY3s7AUvWfzCV9p1A%2Fuploads%2Fgit-blob-a122f8559dec521c79c3840a27e7f2178c627c84%2Fimage%20\(28\).png?alt=media)
