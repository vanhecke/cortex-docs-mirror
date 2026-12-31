# Scheduled Queries reference information
> Reference scheduled query settings and run details in Cortex.
Applies to: XSIAM CLOUD-PM CLOUD-RT AGENTIX
Other versions: XDR `../../../../detect-investigate-and-respond-to-threats/investigate-and-respond-to-cases/build-xql-queries/manage-scheduled-queries/scheduled-queries-reference-information.md`; XDR `../../../cortex-xdr-xql/build-xql-queries/manage-scheduled-queries/scheduled-queries-reference-information.md`; XSIAM `../../../../detect-investigate-and-respond-to-threats/investigation-and-response/build-xql-queries/manage-scheduled-queries/scheduled-queries-reference-information.md`
src: cortex-xsiam/reference-and-developer-docs/cortex-agentix-xql/build-xql-queries/manage-scheduled-queries/scheduled-queries-reference-information, cortex-cloud-posture-management/cases-and-issues/investigation-and-response/build-xql-queries/manage-scheduled-queries/scheduled-queries-reference-information, cortex-cloud-runtime-security/cases-and-issues/investigation-and-response/build-xql-queries/manage-scheduled-queries/scheduled-queries-reference-information, cortex-agentix/reference-and-developer-docs/cortex-agentix-xql/build-xql-queries/manage-scheduled-queries/scheduled-queries-reference-information

The table below lists the common fields in the **Scheduled Queries** page.

| Field | Description |
|---|---|
| **BQL** | Whether the query was created by the native search.
Native search has been deprecated, this field allows you to view data for queries performed before deprecation.
|
| **ISSUED BY** | User who ran or scheduled the query. |
| **MITRE ATT\&CK TACTIC** | MITRE ATT\&CK tactics tagged in the scheduled query. |
| **MITRE ATT\&CK TECHNIQUE** | MITRE ATT\&CK techniques tagged in the scheduled query. |
| **NEXT EXECUTION** |

- For queries that are scheduled to run at a specific frequency, this displays the next execution time.
For queries that were scheduled to run at a specific time and date, this field will show `None`.

|
| **PUBLIC API** | Whether the source executing the query was an XQL query API. |
| **QUERY DESCRIPTION** | Query parameters used to run the query. |
| **QUERY ID** | Unique identifier of the query. |
| **QUERY NAME** |

- For saved queries, the **Query Name** identifies the query specified by the administrator.

- For scheduled queries, the **Query Name** identifies the auto-generated name of the parent query. Scheduled queries also display an icon to the left of the name to indicate that the query is recurring.

[icon: query scheduled]
|
| **QUERY SYNTAX** | The exact syntax used to write the query. |
| **SCHEDULE TIME** | Frequency or time at which the query was scheduled to run. |
| **XQL** | Whether the query was created by XQL search. |
