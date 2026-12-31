# Edit and run queries in Query Center
> Edit and run XQL queries from Query Center in Cortex.
Applies to: XSIAM AGENTIX
src: cortex-xsiam/reference-and-developer-docs/cortex-agentix-xql/build-xql-queries/overview-of-the-query-center/edit-and-run-queries-in-query-center, cortex-agentix/reference-and-developer-docs/cortex-agentix-xql/build-xql-queries/overview-of-the-query-center/edit-and-run-queries-in-query-center

From the **Query Center** you can take action on the **Completed** and **In Progress** queries that are running on your tenant.

Right-click a query to see the available options, where some of the options differ depending on the type of query you've selected. The pivot (right-click) options described below are some of the ones that may require further explanation.

**Note:**
If query limits are applied to your tenant, the number of concurrent running queries is limited per user. If query usage is reaching the defined limit, a system message warns you that a high query load is impacting performance. If you exceed the limit, new queries are blocked until query usage drops. You can view all active queries under **Query Center** → **Active Queries**, and cancel queries to reduce the load.

## View the results of a query

You can view the original results of an XQL query when it was originally run in XQL Search and added to the Query Center.

1. Select **Investigation & Response** → **Search** → **Query Center** → **Query History**.
2.  Identify the XQL query by looking in the **Query Name** and **Query Description** columns.

    The **Query Description** column displays the parameters that were defined for a query. If necessary, use the filter on the column to reduce the number of queries displayed.

[only XSIAM]

    Queries that were created from a Query Builder template are prefixed with the template name.
3. Right-click anywhere in the XQL query row and select **Show results**. The results of queries are retained for 72 hours and then purged. You have the option to **Show results in new tab** or **Show results in same tab**.
4. (Optional) **Export to file** to export the results to a tab-separated values (TSV) file or to a JSON file. You can apply GZIP compression. Very large result sets are compressed automatically to allow the download to complete reliably.
5.  (Optional) Perform additional investigation on the issues.

[/only]

[only AGENTIX]

    Queries that were created from a Query Builder template are prefixed with the template name.
3. Right-click anywhere in the XQL query row and select **Show results**. The results of queries are retained for 72 hours and then purged. You have the option to **Show results in new tab** or **Show results in same tab**.
4. (Optional) In the **Query Results** tab, click the download button to export the results to a tab-separated values (TSV) file or to a JSON file. You can apply GZIP compression. Very large result sets are compressed automatically to allow the download to complete reliably.
5.  (Optional) Perform additional investigation on the issues.

[/only]

    Right-click a value in the results table to see the options for further investigation.

## Run a query

You can run a query again from the Query Center.

1. Select **Investigation & Response** → **Search** → **Query Center** → **Query History**.
2.  Identify the query by looking in the **Query Name** and **Query Description** columns.

    The **Query Description** column displays the parameters that were defined for a query. If necessary, use the filter on the column to reduce the number of queries displayed.
3.  Right-click anywhere in the query row and select **Show results**.

    You have the option to **Show results in new tab** or **Show results in same tab**. The query opens in the XQL search page.
4. Click **Run**.

## Modify a query

After you view the query results as explained in the tasks above, you can change your search parameters to refine the search results or correct a search parameter.

* For queries created in XQL, type your changes in the XQL query field where the original query is listed and the results are displayed in the **Query Results** tab. After modifying the query, you can run, schedule, or save the query.
* For queries created with a Query Builder template, the defined parameters are shown at the top of the **Results** page. Select **Back to edit** to modify the query with the template format or **Continue in XQL** to open the query in XQL.

## Schedule a query to run

You can schedule an XQL query to run on or before a specific date. Cortex creates a new query in the **Query Center**, and when the query completes, it displays a notification in the notification bar.

1. Select **Investigation & Response** → **Search** → **Query Center** → **Query History**.
2. Right-click anywhere in the query and then select **Schedule**.
3. Choose a schedule option and the date and time that the query should run:
   * **Run one time query on a specific date**
   * **Run query by date and time**: Schedule a recurring query.
4.  Click **OK** to schedule the query.

    Cortex creates a new query and schedules it to run on or by the selected date and time.
5.  View the status of the scheduled query on the **Scheduled Queries** page.

    You can also make changes to the query, edit the frequency, view when the query will next run, or disable the query. For more information, see [Manage scheduled queries](../manage-scheduled-queries.md).

## Cancel a query

**Note:**
You can cancel your own queries. To cancel queries run by other users, you must have **View/Edit** permissions for **Configurations** → **Query Management**. By default, Instance administrators have **View/Edit** permission.

On the **Active Queries** tab you can cancel one or more **In Progress** queries. You might want to cancel long-running queries, or cancel queries to reduce tenant consumption. If query limits are applied to your tenant and you exceed the defined limit of concurrent running queries, new queries are blocked until the number of active queries falls below the threshold. Canceling active queries allows you to unblock and run new queries.

1. Select **Investigation & Response** → **Search** → **Query Center** → **Active Queries**.
2. Select one or more queries and click **Cancel Selected Queries**.

**Note:**
* Cancelled queries show a Canceled status. You can see details of all canceled queries in the Query History tab.
* You cannot cancel correlation rule queries.
* If you cancel a scheduled query, only the current query is cancelled. Future recurrences of the scheduled query are not affected.
