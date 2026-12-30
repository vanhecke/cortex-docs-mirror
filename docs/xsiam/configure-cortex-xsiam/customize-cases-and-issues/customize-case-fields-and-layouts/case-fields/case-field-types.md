# Case field types

Path: Cortex XSIAM Documentation > Configure Cortex XSIAM > Customize cases and issues > Customize case fields and layouts > Case fields > Case field types
Source: https://cortex-docs.paloaltonetworks.com/cortex-xsiam/configure-cortex-xsiam/customize-cases-and-issues/customize-case-fields-and-layouts/case-fields/case-field-types
Products: cortex-xsiam
Summary: Explore Cortex XSIAM case field types and select the right format for case data, investigation workflows, and reporting.
Cortex XSIAM case field types determine how case data is captured, displayed, and used. You can create the following case field types:

- Boolean: Incoming values **0**, **false**, and **False** are treated as **False**.
- Boolean: Incoming values **true**, **True**, or any number besides 0 are treated as **True**.
- Boolean: Other values are treated as null.
- Date picker: Adds the date to the field. Supported time formats for validation are ISO 8601 and Epoch. Other values are treated as null. &gt; **Note:** &gt; You cannot set filters, starring rules, automation rules, layout rules, or issue exclusions based on the values in custom timestamp fields.
- Grid (table): Include an interactive, editable grid as a field. For details, see [Create a grid field for a case](create-a-grid-field-for-a-case.md). &gt; **Note:** &gt; When grid field is shown in the **Cases** table, if there are values in the field, they do not display in the **Cases** table. Instead, the column shows **Data Available**.
- HTML: Create and view HTML content. &gt; **Note:** &gt; When an HTML field is shown in the **Issues** table, if there is a value in the field, it does not display in the **Cases** table. Instead, the column shows **Data Available**.
- Long text: Long text is analyzed and tokenized, and entries are indexed as individual words, enabling you to perform advanced searches and use wildcards.
- Long text: Long text fields cannot be sorted and cannot be used in graphical dashboard widgets.
- Long text: While editing a long text field, pressing enter will create a new line. Case is insensitive.
- Markdown: Add markdown-formatted text as a **Template** which is displayed to users in the field. Markdown lets you add basic formatting to text to provide a better end-user experience. &gt; **Note:** &gt; When a Markdown field is shown in the **Cases** table, if there is a value in the field, it does not display in the **Cases** table. Instead, the column shows **Data Available**.
- Multi select / Array: Multi select from a pre-filled list.
- Multi select / Array: An empty array field for the user to add one or more values as a comma-separated list.
- Number: Can contain any number. Default is 0.
- Short Text: Short text is treated as a single unit of text, and is not indexed by word. Advanced search, including wildcards, is not supported.
- Short Text: Short text fields are case insensitive.
- Short Text: While editing a short text field, pressing enter will save and close.
- Short Text: Recommended use is one word entries. Examples: username, email address, etc.
- Single select: Select one from a list of options. Add a list of comma-separated values. By default, the first value is used, unless the checkbox for **Use first as default** is cleared.
- SLA: SLA can be used to trigger a notification when the status affecting the SLA of a case changes. In this example, if the SLA is breached an email is sent to the owner's supervisor. For more information on SLAs, see [Create case timers and SLAs](../../create-slas-for-issue-resolution/create-case-timers-and-slas.md).
- Timer: Timer fields enable you to view how much time has passed since the timer was started and how much time remains until the timer times out. You can also configure a script to run when a timer times out.
- URL: Contains a URL.

> **Note:** ### Note
>
> **Note:** If you make changes to case fields you can update the context data by running a playbook, script, or command. For more information, see [Update case fields](update-case-fields.md).
>
> **Note:** To update dynamic custom case fields, such as SLA and Timer fields, see [Update case timer and SLA fields](../../create-slas-for-issue-resolution/create-case-timers-and-slas/update-case-timer-and-sla-fields.md).
