---
description: >-
  Learn to navigate the Cortex Cloud Command Center, inventory, dashboards, and
  cases for cloud security.
tags:
  - cortex-cloud-runtime
  - cortex-cloud
---

# Use the interface

After you sign in, Cortex Cloud displays Cortex Cloud Command Center, a bird's-eye view of your environment. Cortex Cloud Command Center shows the health of each connected provider, your assets and assets at risk by class (AI, API, Compute, Data, Identity, Network, and Other), and the open cases that need attention: **Active Threats**, **Immediate Threats**, and your **Initiatives**. Below the case summary, it lists the top cases to address and summarizes your vulnerabilities and compliance status. For a description of each part of the dashboard, see [Cortex Cloud Command Center](../dashboards-and-reports/monitor-dashboards-and-reports/dashboard-reference/command-center-reference/cortex-cloud-command-center).

<figure><img src="https://1003524119-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FmxWuY3s7AUvWfzCV9p1A%2Fuploads%2Fgit-blob-8ef4f97ad2a19ea86f376e2135d787c55850ca4d%2Fcortex-cloud-command-center-dashboard.png?alt=media" alt="Cortex Cloud Command Center dashboard"><figcaption></figcaption></figure>

To see a complete list of your assets in one place, including AI models and deployments, applications, APIs, compute instances, data assets, and identities, go to **Inventory > All Assets**.

To view and resolve your cases, go to **Cases & Issues > Cases**. To open a new case, select **Create case**.

![image5.png](https://1003524119-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FmxWuY3s7AUvWfzCV9p1A%2Fuploads%2Fgit-blob-bc4bb6f1f5f72f70f6a28bf80be91db3794b5aa5%2Ff020077808e556010c864ca391306605daa91ee3d34eaf2649509ecbce418f24.png?alt=media)

Now that you have familiarized yourself with Cortex Cloud, consider taking the following actions to begin securing your cloud resources:

* Configure user roles and permissions
* Onboard your cloud accounts and data sources
* View dashboards and assets

## Filter and export tables

### Filter page results

Filter a table to narrow its results to the records you need. Active filter criteria is shown above the results table. You can also filter a single column by specific values using the icon to the right of the column heading.

Filters are persistent. If you leave the page and return, your filters remain active.

**Filter modes**

Tables offer the following filter modes.

<table><thead><tr><th width="127">Mode</th><th width="208">Use it to</th><th>Supports</th></tr></thead><tbody><tr><td><strong>Basic mode</strong></td><td>Filter table results quickly, without writing complex expressions.</td><td>Common field filters shown directly above the results. Each filter includes results that match its value. Results must match all filters.</td></tr><tr><td><strong>Advanced</strong></td><td>Build detailed filters with complex expressions.</td><td>All operators, including ones that exclude values, such as <strong>!=</strong>, <strong>not Contains</strong>, and <strong>!*</strong>. Combine criteria with <strong>AND</strong> and <strong>OR</strong>.</td></tr></tbody></table>

**Switching modes**

To switch modes, select the option at the right of the filter area. You can switch from Basic mode to Advanced mode at any time. Your filters stay in place.

Switching back to Basic mode is not possible if your filters use either of the following:

* An operator that excludes values or sets a range, such as **!=**, **not Contains**, or **!\***.
* **OR** between groups of criteria.

In that case, the **Basic mode** option is disabled. To enable switching back to **Basic mode**, hover over the option name for details as to why it is blocked. One you remove the blocking criteria, the option should be available again.

**How to filter in Basic mode**

1. Above the results table, select **Add filter**.
2. Select a field, or type to search in the list.
3.  Enter or select a value.

    The filter appears above the table, showing the field name and its value. The table results update to match.
4. To filter by another field, select **+**. Results must match all the filters you add.

To change a filter, select it and update the value. To remove a filter, select **X** on the filter. To remove all filters at once, select **Clear All** (the delete icon at the end of the filter row).

{% hint style="info" %}
* A filter with a lock icon is set by the page or view. You can't edit or remove it.
* Some filters show a down arrow instead of an **X**. You can change their value but you can't remove them. **Clear All** resets them to their default value instead of removing them.
{% endhint %}

**How to filter in Advanced mode**

Use Advanced mode to choose an operator for each field and combine criteria with **AND** and **OR**. Depending on the field, operators include **=**, **!=**, **Contains**, **not Contains**, **\***, and **!\***.

1.  In the filter area, select **Advanced**.

    The filter criteria appear above the table.
2. For each field you want to filter by:
   1. Select the field, or search for it.
   2.  Select an operator.

       Use **=** to include results that match the value. Use **!=** to exclude them.
   3.  Enter a value to complete the filter criteria.

       <div data-gb-custom-block data-tag="hint" data-style="info" class="hint hint-info"><p>CMD fields have a 128-character limit. Shorten longer query strings to 127 characters and add an asterisk (*).</p></div>

       You can also select **Include empty values** to include or exclude results where the field is empty.
3. To add more criteria, do one of the following:
   * Select **+AND** inside the filter brackets to show results that match all the criteria.
   * Select **+OR** to show results that match any of the criteria.
4. To see the results, click outside the filter area.

### Save views and filters

You can save filter configurations so you can quickly return to commonly used data selections. Depending on the page you are working on, you can save either views OR filters:

* **Saved views** store table configurations, including filters, so you can quickly switch between commonly used table perspectives.
* **Saved filters** store only the filter criteria, allowing you to quickly apply the same filtering logic again.

These options help you quickly focus on the data most relevant to your workflow.

#### **Saved views**

Saved views store filter configurations for table data, allowing you to quickly return to frequently used filters. You can filter table data by fields such as domain, context, or work queue, configure the columns you want to see, and save the configuration as a reusable view.

Saved views are available on most table-based pages, such as the **Cases** and **Issues** pages. The default view is All (for example, **All Cases**).

Select the arrow next to the view name to see all available views. If you modify filters in an existing view, you can update the view or save the configuration as a new view.

**How to save a view**

1. Apply one or more filters.
2. Select **Save**.
3. Enter a name for the view.
4. Choose whether to share the view.

**Manage views**

Use the three-dot **Actions** menu next to the view name to take the following actions:

* Set the view as the default.
* Share or unshare the view.
* Update the view after modifying filters.
* Delete the view.

{% hint style="info" %}
**Notes:**

* Deleting a shared view removes it for all users.
* You can delete your own saved views.
* To delete views created by other users, you must have the Account administrator or Instance administrator role.
{% endhint %}

#### **Saved filters**

Some pages allow you to save filters instead of views, such as the **IOC** and **BIOC** pages.

Saved filters store filter criteria, allowing you to quickly apply the same filters again. Saved filters help standardize filtering and allow users to quickly apply commonly used search conditions.

**Apply a saved filter**

1. Open the three-dot **Actions** menu in the table filter row.
2. Select **Saved filters** and choose a filter to apply.
3. Click **Apply**.

**Create a filter**

1. Remove all filters from the table.
2. Click **Add filter** and define the filter values.
3. Click **Save** and define a filter name.

**Share or delete a saved filter**

1. Open the three-dot **Actions** menu in the table filter row.
2. Select **Saved filters**.
3. Click the **Actions** menu next to a filter name and select the relevant action.

{% hint style="info" %}
* Deleting a shared filter removes it for all users.
* You can delete your own saved filters.
* To delete filters created by other users, you must have the Account administrator or Instance administrator role.
{% endhint %}

### Share filtered table views

You can copy a link to a table with your filters applied. Any user who opens the link sees the table with the same filters, so they don't need to set the filters up again.

Use a filtered table link to:

* Point other users to the exact data you want them to review, such as high-severity issues or the assets in a specific cloud account.
* Bookmark a filtered view that you use often.
* Add a filtered view to a dashboard, report, internal portal, chat message or email.

#### How to share a filtered table

1. Go to the table that you want to share.
2. Apply one or more filters.
3.  At the end of the filter row, click the more actions icon (⋮), and then select **Copy link to filtered view**.

    The **Link copied to clipboard** message appears.
4. Paste the link where you want to share it, or save it as a bookmark.

When a user opens the link, the table opens with the same filters applied.

{% hint style="info" %}
**Notes:**

* **Copy link to filtered view** appears only when at least one filter is applied. Some tables don't have this option.
* Users you share the link with must have access to the page that the link opens. They see only the data that their permissions allow, so their results might differ from yours.
* If the **Could not copy link** message appears, try again.
{% endhint %}

### Export results

You can export the page results for most pages to a tab-separated values (TSV) file.

1. (**Optional**) Filter page results to reduce the number of results for export.
2.  Select export to file (<img src="https://1003524119-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FmxWuY3s7AUvWfzCV9p1A%2Fuploads%2Fgit-blob-2e7796360d71d97770146127e5a5ad1038b20fde%2Ffdbf6415776977797d7ffbf4b14a1351b78e4f64828e9d1712a3440ff2fd048d.png?alt=media" alt="export-to-file-icon.png" data-size="line">).

    Any results matching your applied filters are exported in TSV format. The TSV format requires a tab separator; automatic detection does not work in the case of multi-event exports.
