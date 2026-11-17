---
description: >-
  Review and prioritize Cortex XSIAM cases using status, severity, scores, and
  saved views.
tags:
  - cortex-xsiam
---

# Review all cases

The main **Cases** page is the starting point for monitoring and managing all cases in your Cortex XSIAM environment. It provides visibility into all cases and their current status, helping you track progress, investigate individual cases, and take remediation actions. Severity indicators, scores, and starred icons help you quickly identify your high-priority cases.

When cases are configured with SLAs, the page helps you monitor SLA adherence and ensure cases progress in line with organizational objectives.

You can access the **Cases** page from **Cases & Issues → Cases**. By default, all open cases are displayed.

### **Viewing modes**

You can control how data is displayed and how the page behaves by choosing both a display mode and a viewing format.

* **Display modes (layout)**: You can choose how to visualize and interact with data on the page. Click the **Display** menu to switch between modes. Any changes that you make to the case fields persist between modes.
  *   **Table view (default view)**

      Displays cases in a table layout with widgets that summarize the table data. Browse the columns in the table to gain insight into key case details, such as status, domain, response status, assigned case team members (including AI agents dispatched to the case), and SLA resolution timers. Widgets are customizable, allowing you to tailor the table for structured analysis and review. For more information about review the information on this view, see [Review the cases table](#review-the-cases-table).
  *   **Split view**

      Displays cases in a split-pane layout that highlights key details and enables you to quickly compare cases, prioritize urgent items, and assess severity and impact at a glance.
* **Viewing formats (behavior)**: You can choose how the page functions. To change format from the **Actions** menu select **Switch to xx view**.
  *   **Default mode**

      Use the latest experience with full support for new features and functionality.
  *   **Legacy mode**

      Use the previous experience for backward compatibility. This mode does not support all newly released functionality. The documentation in this guide describes the product in **default mode**. If you are using **legacy mode**, see [Detailed View](analyze-case-details/detailed-view).

      <div data-gb-custom-block data-tag="hint" data-style="info" class="hint hint-info"><h3>Note</h3><p>Administrators can enable or disable legacy mode. Go to <strong>Configurations</strong> → <strong>General</strong> → <strong>Server Settings</strong> → <strong>Case display modes</strong>.</p></div>

### **Saved table views**

Saved table views are saved filter configurations of table data that help you to focus on the data that most matters to you. You can filter your table data by domain, context, work queue, or other criteria, and save configurations that support your workflow.

The default view on the Cases page is **All Cases**. Click on the arrow next to **All Cases** to see all available saved views. If you change the table filters, you will see a **Modified** label next to the view name. You can create a new saved views. Once you have change the table filters, click the three dots next to the view name to save the new configuration, update an existing saved view, or revert to the original configuration.

### **MSSP and multi-tenant administrators**

For MSSP and multi-tenant administrators, if the Unified Case View is enabled, this view consolidates all cases across your distributed environment, allowing you to view and perform actions on child tenants. If the Unified Case view is disabled, this view displays a single tenant at a time with a drop-down list for moving between tenants in read-only mode.

You can enable this setting from **Settings → Configurations → General → Server Settings → Unified Case View**.

For more information see [Unified case view](additional-case-actions/unified-case-view).

### Review the cases table

The cases table gives you an overview of all your cases. Start by reviewing all cases to identify the ones that need attention. From the table, you can open an individual case to investigate it, or select multiple cases and run bulk actions, such as assigning a case or changing the status.

The following table lists the key columns for review:

<table><thead><tr><th width="134">Information</th><th>Description</th></tr></thead><tbody><tr><td><strong>Severity</strong></td><td>The severity of the case, based on the most severe issue in the case or a manually set value.</td></tr><tr><td><strong>Status</strong></td><td>The current status of the case in its life cycle.</td></tr><tr><td><strong>Score</strong></td><td>The case score, which helps you prioritize cases by risk. Initiative cases don't have a score.</td></tr><tr><td><strong>Domain</strong></td><td>The domain the case belongs to, such as Security or IT. Initiatives appear as a separate domain. For more information, see <a href="#initiatives">Initiatives</a>.</td></tr><tr><td><strong>Issues</strong></td><td>The number of issues in the case, grouped by severity, and the number of issues that are still open.</td></tr><tr><td><strong>Case team</strong></td><td>The case team members. Hover over the case team to see each member, including users, user groups, and agents.</td></tr><tr><td><strong>Assignee</strong></td><td>The main assignee of the case. The assignee's initials appear first in the case team, and hovering shows their name.</td></tr><tr><td><strong>Response status</strong></td><td>The status of the remediation actions running on the case: <strong>Running</strong>, <strong>Pending</strong>, <strong>Error</strong>, or <strong>Completed</strong>. <strong>N/A</strong> means that no remediation actions are running.</td></tr><tr><td><strong>Resolution timers</strong></td><td>Timers that measure how long a case has been in progress. If SLAs are configured, SLA timers show the time left before the SLA is breached.</td></tr></tbody></table>

{% hint style="info" %}
The columns that you see depend on your table configuration. To add or remove columns, use the table column settings.
{% endhint %}

#### **Initiatives**

Initiative cases are tracked in their own domain. Use the **Domain** filter to view initiatives separately from your other cases. Initiative cases work differently from other cases:

* They don't have a case score.
* They can't be merged with other cases.

For more information, see [Case initiatives](../overview-of-cases/case-initiatives).
