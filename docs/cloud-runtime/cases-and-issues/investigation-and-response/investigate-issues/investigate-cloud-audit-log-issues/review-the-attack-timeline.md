# Review the attack timeline

Path: Cortex Cloud Runtime Security > Cases and issues > Investigation and response > Investigate issues > Investigate cloud audit log issues > Review the attack timeline
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-runtime-security/cases-and-issues/investigation-and-response/investigate-issues/investigate-cloud-audit-log-issues/review-the-attack-timeline
Products: cortex-cloud-runtime, cortex-cloud
Summary: Review cloud audit events to understand the activity surrounding an issue.
Rebuild the order of cloud operations around a cloud audit log issue, and inspect the original provider record for each event.

The attack timeline lists the cloud audit events for the issue, including authentications and write operations. Review the attack timeline after the attack graph and indicators to see what the actor did before and after the event that triggered the issue.

**Prerequisites:**

* The issue is a cloud audit log issue. For eligibility, see [Investigate cloud audit log issues]().

### Review the timeline

1. In the attack timeline header, select a view:
   * **Timeline view** shows one row for each event or group of events, with markers between days.
   * **Table view** shows the events in a table. To sort the table, select a column header.
2. Find the event labeled **Triggered the issue**. Work outward from the triggering event to find what came before and after.
3. To narrow the window, set the **Time range** filter. To return to the default window, select **Clear filter**.
4. To change the order in **Timeline view**, select **Sort by time**. The newest events appear first by default.
5. A grouped row shows the number of events, such as **12 cloud events detected**. To list the events in the group, select **View 12 events**. To return to the full timeline, select **Back**.

More events load as you scroll through the attack timeline. When no events are found, the attack timeline shows "No events found" and "No cloud audit events were found for this issue."

### Inspect an event

1. Select an event. The event panel opens.
2. Review **Actor** and **Source IP address** to confirm who performed the operation and from where.
3. Review **Action status**. Repeated **Permission denied** or **Failed** statuses can show enumeration or privilege probing.
4. To read the original provider record, review **Raw event (JSON)**. To copy the raw event for a ticket or another tool, select **Copy**.
