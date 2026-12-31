# Case timeline
> Use the case timeline to track events, actions, and investigation evidence in Cortex.
Applies to: XSIAM XDR CLOUD-PM CLOUD-RT AGENTIX
src: cortex-xsiam/detect-investigate-and-respond-to-threats/investigation-and-response/analyze-and-resolve-cases/analyze-case-details/case-timeline, cortex-xdr/detect-investigate-and-respond-to-threats/investigate-and-respond-to-cases/analyze-and-resolve-cases/analyze-case-details/case-timeline, cortex-cloud-posture-management/cases-and-issues/analyze-and-resolve-cases/analyze-case-details/case-timeline, cortex-cloud-runtime-security/cases-and-issues/analyze-and-resolve-cases/analyze-case-details/case-timeline, cortex-agentix/detect-investigate-and-respond-to-threats/investigation-and-response/analyze-and-resolve-cases/analyze-case-details/case-timeline

[only XSIAM]

Access the case timeline to see a chronological record of security events and analyst actions in Cortex XSIAM.

[/only]

[only XDR CLOUD-PM CLOUD-RT AGENTIX]

Access the case timeline to see a chronological record of security events and analyst actions.

[/only]

### **Overview of the timeline**

The case timeline maps the full lifecycle of a security case by consolidating attack events, analyst activities, and system actions. You can enrich the timeline by adding your own records, including evidence, notes, and relevant information to provide a single source of truth for tracking investigations and auditing actions.

Navigate the timeline using the following modes:

* **Journal mode** (the default view) offers a chronological, story-like narrative with records displayed as tiles, automatically grouping consecutive activities from the same actor to reduce noise.
* **Table mode** serves as a detailed working tool where you can efficiently filter, sort, and analyze records in a spreadsheet format to uncover specific patterns or actionable insights.

### **Access and review the timeline**

[only XSIAM XDR AGENTIX]

To access the case timeline, click on **Overview** or **Detailed View** and select **Timeline** from the drop-down menu. In the case timeline, switch between **Table view** or **Journal view** by clicking on the respective icons [icon: timeline icons].

[/only]

[only CLOUD-PM CLOUD-RT]

To access the case timeline, click on Overview or Detailed View and select Timeline from the drop-down menu. In the case timeline, switch between Table view or Journal view by clicking on the respective icons [[icon: timeline icons]](https://docs-cortex.paloaltonetworks.com/viewer/attachment/BNCvOg6pEdBp~axnn92pBQ/~oQS73s9Amnn2~ZN3I1rBQ-BNCvOg6pEdBp~axnn92pBQ).

[/only]

Explore your timeline as follows:

* **Filter and sort records:** You can filter by record type, source, tag, and other fields, and sort records by record creation time or by the time the event occurred.
* **Expand clusters:** In Journal Mode, records that share the same actor, type and certain subtypes, are clustered together. Expand clusters to see the individual records or click a cluster to open a card showing a summary of the clustered records.
* **Review and create custom timelines:** Custom timelines allow you to categorize your investigation records and focus on a particular aspect of the investigation. The default case timeline lists all case records. Click Case timeline to see a list of all defined timelines.
*   **Review record details:** Click any record or table row to open a record card that expands to display full metadata, context, attachments, and linked queries.

    You can take the following actions on a record:

    * **Mark a record as evidence:** Use this to prioritize key observations for formal reporting and investigation workflows. Marking a record pins it to the **Evidence** area in the case overview, ensuring your most critical observations are organized and immediately accessible.
    * **Add or edit tags:** Use tags to add descriptive metadata to your records. This allows you to categorize activities for targeted filtering and search, and helps you organize the timeline into custom views based on specific investigation needs.

### **Create a new record**

You can manually add records to the timeline to document observations or notes.

1. Click **Add Record**.
2.  Select a record **Type**.

    The subtype is automatically set to **Note added**.
3. Specify the **Occurred at time**. This is the date and time when the event actually occurred.
4. Provide a name and description of the record. The description is displayed in the Journal view list and helps you identify the record.
5. (Optional) Add **Tags** for categorization.
6. (Optional) Add **Query Results**. You can refer to a specific query execution ID to attach and render results as a table within the record.
7. (Optional) Attach files such as screenshots, logs, or documents. Supported formats include images (.png, .jpg, .gif) and text-based files (.txt, .csv, .json). Records with attached files are identified by the **Attachments** label.
8. (Optional) Mark the record as evidence. Use this flag to prioritize key observations. Records marked as evidence are identified by the **Evidence** label.

### **Register a playbook task as a case timeline record**

You can configure playbook tasks to register the task results in the case timeline record. When creating or editing a playbook task, in the **Advanced** tab, enable **Register as case timeline record**. Enter a **Record name** for the case timeline. You can add an optional **Description** and **Tags,** and you can also **Mark as Evidence** and provide an evidence comment.

### **Mark a record as evidence**

You can mark any timeline record as evidence to prioritize key observations for formal reporting and investigation workflows.

Once marked, the record appears in the **Evidence** tab in the **Case Overview**. This area displays record details and evidence metadata, and identifies who flagged the record as evidence. If the record includes attachments in a renderable format (text, image, or PDF), you can preview them inline within the **Evidence** tab. In this tab, you can choose the specific evidence that you want to view from the drop-down menu in the top right corner.

Take one of the following actions to mark a record as evidence:

* Right-click a record and select **Mark as evidence**.
* When creating a new record or editing an existing one, select **Mark as evidence**.

The system automatically populates the **Evidence Title** with the record name and sets the **Evidence Flag Time** to the current time.

[only XSIAM XDR AGENTIX]

**Note:**
If you unmark a record as evidence, the evidence flag is removed but the underlying timeline record and its attachments are not deleted.

[/only]

[only CLOUD-PM CLOUD-RT]

If you unmark a record as evidence, the evidence flag is removed but the underlying timeline record and its attachments are not deleted.

[/only]

### **Custom timelines**

Within the case timeline, you can set up additional timelines that act as "quick filters" for sorting and filtering specific records to help you focus on particular aspects of an investigation.

You can add a record to one or more timelines. Take the following steps:

1. Right-click the record you want to add and select **Add to timeline**.
2.  In the **Add to timeline** modal, select one or more timelines from the list.

    To create a new timeline, type a name for the new timeline and press **Enter**.
3. Click **Add**.
