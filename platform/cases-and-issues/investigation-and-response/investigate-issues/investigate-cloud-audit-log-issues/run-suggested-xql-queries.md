# Run suggested XQL queries
> Investigate a cloud audit log issue with suggested XQL queries.
Applies to: CLOUD-RT
src: cortex-cloud-runtime-security/cases-and-issues/investigation-and-response/investigate-issues/investigate-cloud-audit-log-issues/run-suggested-xql-queries

Continue a cloud audit log investigation in XQL with queries built from the identities and assets in the issue.

The suggested XQL queries section offers preconfigured XQL queries based on the identities and assets in the issue. Run the suggested queries after reviewing the attack timeline to explore logs beyond the events behind the issue. **Investigate further - suggested XQL queries** is the last of the four parts in the issue card **Evidence** section, and is hidden when no suggested queries are available.

**Prerequisites:**

* The issue is a cloud audit log issue.

### Open a suggested query

1. In **Investigate further - suggested XQL queries**, review the query cards. Each query card describes what the query returns.
2. On the query card, select **Open in XQL**.\
   The XQL search page opens in a new tab with the query and time frame set, and the query runs.
3. To refine the results, edit the query and then run it again.
