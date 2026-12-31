# Use context data in a playbook
> Use Cortex context data in playbooks for dynamic workflow execution.
Applies to: XSIAM XDR CLOUD-PM CLOUD-RT
Other versions: AGENTIX `../../../configure-cortex-agentix/automations/context-data/use-context-data-in-a-playbook.md`
src: cortex-xsiam/configure-cortex-xsiam/automations/context-data/use-context-data-in-a-playbook, cortex-xdr/detect-investigate-and-respond-to-threats/investigate-and-respond-to-cases/automation/context-data/use-context-data-in-a-playbook, cortex-cloud-posture-management/cases-and-issues/investigation-and-response/automation/context-data/use-context-data-in-a-playbook, cortex-cloud-runtime-security/cases-and-issues/investigation-and-response/automation/context-data/use-context-data-in-a-playbook

In Cortex you can use context data (from an issue or case) in playbooks, and you can use playbook tasks to update context data. You can:

* Use the information stored in the issue context data as task inputs and outputs in a playbook.
  *   To access data that is stored in the issue context data, use the keyword `issue`.

[only XSIAM]

      Example:

      To access the `status` value in the issue context data, use the following syntax:

      ```
      ${issue.status}
      ```
  *   To access data that is stored in the parent case context data, use the keyword `parentIncidentContext`.

      Example:

[/only]

[only XDR CLOUD-PM CLOUD-RT]

      Example 43.

      To access a the `status` value in the issue context data, use the following syntax:

      ```programlisting
      ${issue.status}
      ```
  *   To access data that is stored in the parent case context data, use the keyword `parentIncidentContext`.

      Example 44.

[/only]

      To access the `hostname` value in the case context data, use the following syntax:

[only XSIAM]

      ```
      ${parentIncidentContext.hostname}
      ```
*   Set a breakpoint in a playbook that reviews context data after a specific task.

[/only]

[only XDR CLOUD-PM CLOUD-RT]

      ```programlisting
      ${parentIncidentContext.hostname}
      ```
*   Set a breakpoint in a playbook that reviews context data after a specific task.

[/only]

[only XSIAM XDR CLOUD-PM]

    This is available when using the debugger. As context data may be updated during a playbook run, setting a breakpoint enables you to pause the playbook execution, review the context data, and take action if necessary. Breakpoints can be useful when designing and troubleshooting playbooks. For more information, see [Test your playbook](../playbooks/build-your-playbook/test-your-playbook.md).
*   Add a task that writes playbook data to the case context.

[/only]

[only CLOUD-RT]

    This is available when using the debugger. As context data may be updated during a playbook run, setting a breakpoint enables you to pause the playbook execution, review the context data, and take action if necessary. Breakpoints can be useful when designing and troubleshooting playbooks. For more information, see Test your playbook.
*   Add a task that writes playbook data to the case context.

[/only]

    When you add data to the case context, you can use this data to run playbooks on any of the issues that are included in the case.

    To write playbook data to the case context, use the `setParentIncidentContext` script in a standard task. For more information, see [Add context data to a case](add-context-data-to-a-case.md).

[only XSIAM]

    Users with Trigger Playbook permissions on a given issue may still be able to modify the parent case via commands and scripts, even without full access to the case.

[/only]

[only XDR CLOUD-PM CLOUD-RT]

### Caution
Users with Trigger Playbook permissions on a given issue may still be able to modify the parent case via commands and scripts, even without full access to the case.

[/only]

For more information about playbooks, see [Playbooks overview](../playbooks/playbooks-overview.md).

### **Context data in sub-playbooks**

By default, the context data for sub-playbooks is stored in a separate context key. Consider the following information:

* When a task in a main playbook accesses context data, it does not have direct access to sub-playbook data.
* When a task in a sub-playbook accesses context data, it does not have direct access to the main playbook data.
* If the sub-playbook has been configured to share globally, the sub-playbook context data is available to the main playbook and vice versa.

[only XSIAM]

**Note:**
Generic polling does not work if a playbook’s context data is shared globally. For more information, see [Playbook polling](../playbooks/build-your-playbook/customize-your-playbook/configure-a-sub-playbook-loop.md).

[/only]

### **Use case: Use context data in a Jira ticketing system**

In this use case, a Jira ticketing system is used to manage issues and reduce duplicate tickets.

**Issue:** When an action is taken on an endpoint, some cases contain multiple issues for the same endpoint. If each issue runs a playbook on the same endpoint, duplicate tickets are created for each case.

[only XSIAM]

**Solution:** This playbook checks existing endpoints and Case IDs and decides whether to create a new ticket or to add the data to an existing ticket, and therefore reduces duplicate tickets in the case.

[/only]

[only XDR]

**Solution:** This playbook checks existing endpoints and Case IDs and decides whether to create a new ticket or to add the data to an existing ticket, and therefore, reduces duplicate tickets in the case

.png?alt=media)

[/only]

[only CLOUD-PM CLOUD-RT]

**Solution:** This playbook checks existing endpoints and Case IDs and decides whether to create a new ticket or to add the data to an existing ticket, and therefore, reduces duplicate tickets in the case.\
.png?alt=media)

[/only]

The playbook flow is described in the following steps:

[only XSIAM]

1.  After checking that the Jira v3 integration is enabled, in this task the playbook adds the `EndpointFromAlerts` key to the case context by retrieving the `alert.hostname` and using the `setParentIncidentContext` script.

2.  In this task, the playbook checks if there is an open ticket for the case by retrieving the `parentIncidentContext.TicketID`.

3.  If there is no open ticket, a new ticket is created in Jira and the TicketID is added to the case context.

4.  If there is an open ticket, this task checks whether there is an open ticket for the endpoint by comparing the `alert.hostname` (issue endpoint) to the `parentIncidentContent.EndpointFromAlerts` key.

5.  After retrieving the `alert.hostname` in the `parentIncidentContext.EndpointFromAlerts` context, if there is no open ticket for the endpoint, the playbook updates the Jira ticket for the case.

    In this example, you can see that the `EndpointFromAlerts` and `TicketID` has been added to the case context data.

[/only]

[only XDR]

1. After checking that the Jira v3 integration is enabled, in this task the playbook adds the `EndpointFromAlerts` key to the case context by retrieving the `alert.hostname` and using the `setParentIncidentContext` script\
   .png?alt=media)
2. In this task, the playbook checks if there is an open ticket for the case by retrieving the `parentIncidentContext.TicketID`\
   .png?alt=media)
3. If there is no open ticket, a new ticket is created in Jira and the TicketID is added to the case context\
   .png?alt=media)
4. If there is an open ticket, this task checks whether there is an open ticket for the endpoint by comparing the `alert.hostname` (issue endpoint) to the `parentIncidentContent.EndpointFromAlerts` key\
   .png?alt=media)
5.  After retrieving the `alert.hostname` in the `parentIncidentContext.EndpointFromAlerts` context, if there is no open ticket for the endpoint, the playbook updates the Jira ticket for the case.

[/only]

[only CLOUD-PM CLOUD-RT]

1. After checking that the Jira v3 integration is enabled, in this task the playbook adds the `EndpointFromAlerts` key to the case context by retrieving the `alert.hostname` and using the `setParentIncidentContext` script\
   .png?alt=media)
2. In this task, the playbook checks if there is an open ticket for the case by retrieving the `parentIncidentContext.TicketID`\
   .png?alt=media)
3. If there is no open ticket, a new ticket is created in Jira and the TicketID is added to the case context.\
   .png?alt=media)
4. If there is an open ticket, this task checks whether there is an open ticket for the endpoint by comparing the `alert.hostname` (issue endpoint) to the `parentIncidentContent.EndpointFromAlerts` key\
   .png?alt=media)
5.  After retrieving the `alert.hostname` in the `parentIncidentContext.EndpointFromAlerts` context, if there is no open ticket for the endpoint, the playbook updates the Jira ticket for the case.

[/only]

[only XDR CLOUD-PM CLOUD-RT]

    In this example, you can see that the `EndpointFromAlerts` and `TicketID` has been added to the case context data\
    .png?alt=media)

[/only]
