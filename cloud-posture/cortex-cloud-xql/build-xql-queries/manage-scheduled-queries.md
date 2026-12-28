---
description: Learn how to manage your scheduled and recurring queries.
tags:
  - cortex-cloud-posture
  - cortex-cloud
---

# Manage scheduled queries

{% hint style="info" %}
Scheduled Queries requires **View/Edit** RBAC permissions for **Scheduled Queries** (under **Investigation & Response** → **Search**). With these permissions, you can manage existing scheduled queries, including the ability to enable, disable, rename, delete, and modify execution schedules.
{% endhint %}

The **Scheduled Queries** page displays information about your scheduled and recurring queries. From this page, you can edit scheduled query parameters, view previous executions, disable, and remove scheduled queries. Right-click a query to see the available options.

## View executed queries

1. Select **Investigation & Response** → **Search** → **Scheduled Queries**.
2.  Locate the scheduled query for which you want to view previous executions.

    If necessary, use the **Filter** to reduce the number of queries returned.
3.  Right-click anywhere in the query row, and select **Show executed queries**.

    Cortex Cloud filters the queries on the **Query Center**.

## Edit the query frequency

1. Select **Investigation & Response** → **Search** → **Scheduled Queries**.
2.  Locate the scheduled query that you want to edit.

    If necessary, use the **Filter** to reduce the number of queries returned.
3. Right-click anywhere in the query row and then select **Edit**.
4. Adjust the schedule settings, and then click **OK**.

## Scheduled Queries reference information

The table below lists the common fields in the **Scheduled Queries** page.

| Field                 | Description                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          |
| --------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **BQL**               | <p>Whether the query was created by the native search.</p><p>Native search has been deprecated, this field allows you to view data for queries performed before deprecation.</p>                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     |
| **ISSUED BY**         | User who ran or scheduled the query.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 |
| **NEXT EXECUTION**    | <ul><li><p>For queries that are scheduled to run at a specific frequency, this displays the next execution time.</p><p>For queries that were scheduled to run at a specific time and date, this field will show <code>None</code>.</p></li></ul>                                                                                                                                                                                                                                                                                                                                                                                                                                     |
| **PUBLIC API**        | Whether the source executing the query was an XQL query API.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         |
| **QUERY DESCRIPTION** | Query parameters used to run the query.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              |
| **QUERY ID**          | Unique identifier of the query.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      |
| **QUERY NAME**        | <ul><li>For saved queries, the <strong>Query Name</strong> identifies the query specified by the administrator.</li><li>For scheduled queries, the <strong>Query Name</strong> identifies the auto-generated name of the parent query. Scheduled queries also display an icon to the left of the name to indicate that the query is recurring.</li></ul><p><img src="https://1107972533-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FHpcayc1yGiwVhvGJ7DK1%2Fuploads%2Fgit-blob-cb59db61a6da9c065c6cfff3da30e8b457ea687c%2F945b06800080b0f23d1db8b6508b8c13212c7d35d2621d503499d3a563ea073c.png?alt=media" alt="query-scheduled.png" data-size="original"></p> |
| **QUERY SYNTAX**      | The exact syntax used to write the query.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            |
| **SCHEDULE TIME**     | Frequency or time at which the query was scheduled to run.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                           |
| **XQL**               | Whether the query was created by XQL search.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         |
