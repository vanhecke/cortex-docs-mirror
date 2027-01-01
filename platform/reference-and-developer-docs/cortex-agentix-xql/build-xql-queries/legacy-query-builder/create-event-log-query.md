# Create event log query
> Create legacy event log queries in Cortex.
Applies to: XSIAM CLOUD-PM CLOUD-RT AGENTIX
Other versions: XDR `../../../../detect-investigate-and-respond-to-threats/investigate-and-respond-to-cases/build-xql-queries/legacy-query-builder/create-event-log-query.md`; XDR `../../../cortex-xdr-xql/build-xql-queries/legacy-query-builder/create-event-log-query.md`; XSIAM `../../../../detect-investigate-and-respond-to-threats/investigation-and-response/build-xql-queries/legacy-query-builder/create-event-log-query.md`
src: cortex-xsiam/reference-and-developer-docs/cortex-agentix-xql/build-xql-queries/legacy-query-builder/create-event-log-query, cortex-cloud-posture-management/cortex-cloud-xql/build-xql-queries/xql-query-entities/create-event-log-query, cortex-cloud-runtime-security/cases-and-issues/investigation-and-response/build-xql-queries/legacy-query-builder/create-event-log-query, cortex-agentix/reference-and-developer-docs/cortex-agentix-xql/build-xql-queries/legacy-query-builder/create-event-log-query

[only XSIAM CLOUD-PM CLOUD-RT]

From **XQL Search**, you can search Windows and Linux event log attributes and investigate event logs across endpoints with a Cortex XDR agent installed.

[/only]

[only AGENTIX]

From **XQL Search**, you can search Windows and Linux event log attributes and investigate event logs across hosts with a Cortex XDR agent installed.

[/only]

Some examples of event log queries you can run include:

[only XSIAM CLOUD-PM CLOUD-RT]

* Critical level messages on specific endpoints.
* Message descriptions with specific keywords on specific endpoints.

[/only]

[only AGENTIX]

* Critical level messages on specific hosts.
* Message descriptions with specific keywords on specific hosts.

[/only]

### How to build an event log query

1. From Cortex , select **Investigation & Response** → **Search** → **Query Templates**. If the page opens in Default mode, click the vertical ellipsis (⋮) and select **Switch to Legacy mode**.
2. Select **EVENT LOG**.
3.  Enter the search criteria for your Windows or Linux event log query.

    Define any event attributes for which you want to search. By default, Cortex will return the events that match the attribute you specify. To exclude an attribute value, toggle the **`=`** option to **`=!`**. Attributes are:

    * **PROVIDER NAME**: The provider of the event log.
    * **USERNAME**: The username associated with the event.
    * **EVENT ID**: The unique ID of the event.
    * **LEVEL**: The event severity level.
    * **MESSAGE**: The description of the event.

[only XSIAM CLOUD-PM CLOUD-RT]

    To specify an additional exception (match this value except), click the **+** to the right of the value and specify the exception value.
4.  (_Optional_) Limit the scope to an endpoint or endpoint attributes:

[/only]

[only AGENTIX]

    To specify an additional exception (match this value except), click the **+** to the right of the value and specify the exception value.
4.  (_Optional_) Limit the scope to a host or host attributes:

[/only]

[shared B0050 B0051]

    * **HOST**: **HOST NAME**, **HOST IP** address, **HOST OS**, **HOST MAC ADDRESS**, or **INSTALLATION TYPE**.
    * **INSTALLATION TYPE** can be either Cortex XDR agent or Data Collector.
    * **PROCESS**: **NAME**, **PATH**, **CMD**, **MD5**, **SHA256**, **USER NAME**, **SIGNATURE**, or **PID**.
5.  Specify the time period for which you want to search for events.

    Options are **Last 24H** (hours), **Last 7D** (days), **Last 1M** (month), or select a **Custom** time period.
6.  Choose when to run the query.

[shared B0054]

    While the query is running, you can always navigate away from the page, and a notification is sent when the query completes. You can also **Cancel** the query or run a new query, where you have the option to **Run only new query (cancel previous)** or **Run both queries**.
7. When you are ready, view the results of the query. For more information, see [Review XQL query results](../how-to-build-xql-queries/review-xql-query-results.md).
