# Query Center reference information

Path: Cortex Cloud Runtime Security > Cases and issues > Investigation and response > Build XQL queries > Overview of the Query Center > Query Center reference information
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-runtime-security/cases-and-issues/investigation-and-response/build-xql-queries/overview-of-the-query-center/query-center-reference-information
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-runtime-security/graph-search/edit-and-run-queries-in-query-center/query-center-reference-information
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-posture-management/cases-and-issues/investigation-and-response/build-xql-queries/overview-of-the-query-center/query-center-reference-information
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-posture-management/graph-search/edit-and-run-queries-in-query-center/query-center-reference-information
Source: https://cortex-docs.paloaltonetworks.com/cortex-xdr/detect-investigate-and-respond-to-threats/investigate-and-respond-to-cases/build-xql-queries/overview-of-the-query-center/query-center-reference-information
Source: https://cortex-docs.paloaltonetworks.com/cortex-xdr/reference-and-developer-docs/cortex-xdr-xql/build-xql-queries/overview-of-the-query-center/query-center-reference-information
Applies to: Cortex Cloud, Cortex XDR
Products: cortex-cloud, cortex-cloud-runtime
Summary: Review Query Center fields and capabilities.

The table below lists the common fields in the Query Center, where the options differ for an XQL query versus a Graph Search query.

- **BQL**: Indicates whether the Cortex Query Language (XQL) query was created by the native search.
Native search has been deprecated; this field allows you to view data for XQL queries performed before deprecation.
- **COMPUTE UNIT USAGE**: For XQL queries, indicates the number of query units that were used to execute the API query and Cold Storage query.
- **ISSUED BY**: **Shown by default.** For XQL queries, indicates the user who ran or scheduled the query. For Graph Search queries, indicates the user who ran the query.
- **DURATION (SEC)**: Number of seconds it took to execute the XQL query.
- **EXECUTION ID**: Unique identifier of XQL and Graph Search queries in the tenant. The identifier ID generated for queries executed in Cortex Cloud and XQL query API.
- **NUM OF RESULTS**: **Shown by default.** Number of results returned by the query.
- **PUBLIC API**: Whether the source executing the XQL query was an XQL query API.
- **QUERY DESCRIPTION**: **Shown by default.** Query parameters used to run the query.
- **QUERY ID**: Unique identifier of the query.
- **QUERY NAME**: For saved queries, the **Query Name** identifies the query specified according to a randomly generated number.
- XQL queries use the format **XQL-QUERY-**, such as **XQL-QUERY-12**.
- Graph Search queries use the format **Graph-Query-**, such as **Graph-Query-1247**.
- **QUERY NAME**: XQL queries use the format **XQL-QUERY-**, such as **XQL-QUERY-12**.
- **QUERY NAME**: Graph Search queries use the format **Graph-Query-**, such as **Graph-Query-1247**.
- **QUERY NAME**: For scheduled queries, the **Query Name** identifies the auto-generated name of the parent XQL query. Scheduled queries also display an icon to the left of the name to indicate that the XQL query is recurring.
- **QUERY STATUS**: XQL queries:
- **Queued**: The query is queued and will run when there is an available slot.
- **Running**
- **Failed**
- **Partially completed**: The query was stopped after exceeding the maximum number of permitted results. The default results for any query is a maximum of 1,000,000 results, when no limit is explicitly stated in the query. Queries based on XQL query entities are limited to 10,000 results. To reduce the number of results returned, you can adjust the query settings and rerun.
- **Stopped**: The query was stopped by an administrator.
- **Completed**
- **Deleted**: The query was pruned.
- **QUERY STATUS**: **Queued**: The query is queued and will run when there is an available slot.
- **QUERY STATUS**: **Running**
- **QUERY STATUS**: **Failed**
- **QUERY STATUS**: **Partially completed**: The query was stopped after exceeding the maximum number of permitted results. The default results for any query is a maximum of 1,000,000 results, when no limit is explicitly stated in the query. Queries based on XQL query entities are limited to 10,000 results. To reduce the number of results returned, you can adjust the query settings and rerun.
- **QUERY STATUS**: **Stopped**: The query was stopped by an administrator.
- **QUERY STATUS**: **Completed**
- **QUERY STATUS**: **Deleted**: The query was pruned.
- **QUERY STATUS**: Graph Search queries:
- **Failed**
- **Completed**
- **QUERY STATUS**: **Failed**
- **QUERY STATUS**: **Completed**
- **QUERY SYNTAX**: The exact syntax used to write the query.
- **RESULTS SAVED**: **Shown by default.** For XQL queries, you can choose whether to save the query results, so the output of the field is either **Yes** or **No**. Yet, for Graph Search queries, the results can't be saved and must be run each time again, so the field is always **No**.
- **SIMULATED COMPUTE UNITS**: Number of XQL query units that were used to execute the Hot Storage query.
- **Source**: Source from which the query was run, for example Playbook, Report, or Investigation.
- **Source ID**: ID of the source from where the query was run.
- **Source Name**: Name of the source from where the query was run.
- **TIMESTAMP**: **Shown by default.** Date and time the query was created.
- **XQL**: Indicates whether the XQL query was created by an XQL search.
