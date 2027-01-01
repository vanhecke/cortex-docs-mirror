# Create network connections query
> Create legacy network connection queries in Cortex.
Applies to: XSIAM CLOUD-PM CLOUD-RT AGENTIX
Other versions: XDR `../../../../detect-investigate-and-respond-to-threats/investigate-and-respond-to-cases/build-xql-queries/legacy-query-builder/create-network-connections-query.md`; XDR `../../../cortex-xdr-xql/build-xql-queries/legacy-query-builder/create-network-connections-query.md`; XSIAM `../../../../detect-investigate-and-respond-to-threats/investigation-and-response/build-xql-queries/legacy-query-builder/create-network-connections-query.md`
src: cortex-xsiam/reference-and-developer-docs/cortex-agentix-xql/build-xql-queries/legacy-query-builder/create-network-connections-query, cortex-cloud-posture-management/cortex-cloud-xql/build-xql-queries/xql-query-entities/create-network-connections-query, cortex-cloud-runtime-security/cases-and-issues/investigation-and-response/build-xql-queries/legacy-query-builder/create-network-connections-query, cortex-agentix/reference-and-developer-docs/cortex-agentix-xql/build-xql-queries/legacy-query-builder/create-network-connections-query

[only XSIAM CLOUD-PM CLOUD-RT]

From XQL Search, you can investigate network events stitched across endpoints and the Palo Alto Networks Next-Generation Firewall logs.

[/only]

[only AGENTIX]

From XQL Search, you can investigate network events stitched across hosts and the Palo Alto Networks Next-Generation Firewall logs.

[/only]

Some examples of a network query you can run include:

[only XSIAM CLOUD-PM CLOUD-RT]

* Source and destination of a process.
* Network connections that included a specific App ID
* Processes that created network connections.
* Network connections between specific endpoints.

[/only]

[only AGENTIX]

* Source and destination of a process.
* Network connections that included a specific App ID
* Processes that created network connections.
* Network connections between specific hosts.

[/only]

### How to build a network connection query

1. From Cortex, select **Investigation & Response** → **Search** → **Query Templates**. If the page opens in Default mode, click the vertical ellipsis (⋮) and select **Switch to Legacy mode**.
2. Select **NETWORK CONNECTIONS**.
3. Enter the search criteria for the network events query.
   *   Network attributes: Define any additional process attributes for which you want to search. Use a pipe (**`|`**) to separate multiple values (for example **`80|8080`**). By default, Cortex will return the events that match the attribute you specify. To exclude an attribute value, toggle the **`=`** option to **`=!`**. Options are:

       * **APP ID**: App ID of the network.
       * **PROTOCOL**: Network transport protocol over which the traffic was sent.
       * **SESSION STATUS**
       * **FW DEVICE NAME**: Firewall device name.
       * **FW RULE**: Firewall rule.
       * **FW SERIAL ID**: Firewall serial ID.
       * **PRODUCT**
       * **VENDOR**

[shared B0048]

    Specify one or more attributes for the source.

[shared B0049]

    * **HOST NAME**: Name of the source.
    * **HOST IP**: IP address of the source.
    * **HOST OS**: Operating system of the source.
    * **PROCESS NAME**: Name of the process.
    * **PROCESS PATH**: Path to the process.
    * **CMD**: Command-line used to initiate the process, including any arguments, up to 128 characters.
    * **MD5**: MD5 hash value of the process.
    * **SHA256**: SHA256 hash value of the process.
    * **PROCESS USER NAME**: User who executed the process.
    * **SIGNATURE**: Signing status of the parent process: Signature Unavailable, Signed, Invalid Signature, Unsigned, Revoked, Signature Fail.
    * **PID**: Process ID of the parent process.
    * **IP**: IP address of the process.
    * **PORT**: Port number of the process.
    * **USER ID**: ID of the user who executed the process.
    * **Run search for both the process and the Causality actor**: The causality actor—also referred to as the causality group owner (CGO)—is the parent process in the execution chain that the app identified as being responsible for initiating the process tree. Select this option if you want to apply the same search criteria to the causality actor. If you clear this option, you can then configure different attributes for the causality actor.
5.  (Optional) Limit the scope to a destination.

[shared B0049]

    Specify one or more of the following attributes:

    * **REMOTE IP**: IP address of the destination.
    * **COUNTRY**: Country of the destination.
    * Destination **TARGET HOST**,**NAME**, **PORT**, **HOST NAME**, **PROCESS USER NAME**, **HOST IP**, **CMD**, **HOST OS**, **MD5**, **PROCESS PATH**, **USER ID**, **SHA256**, **SIGNATURE**, or **PID**
6.  Specify the time period for which you want to search for events.

[shared B0053 B0054]

[only XSIAM CLOUD-PM AGENTIX]

    While the query is running, you can always navigate away from the page and a notification is sent when the query completes. You can also **Cancel** the query or run a new query, where you have the option to **Run only new query (cancel previous)** or **Run both queries**.
8. When you are ready, view the results of the query. For more information, see [Review XQL query results](../how-to-build-xql-queries/review-xql-query-results.md).

[/only]

[only CLOUD-RT]

    While the query is running, you can always navigate away from the page and a notification is sent when the query completes. You can also **Cancel** the query or run a new query, where you have the option to **Run only new query (cancel previous)** or **Run both queries**.
8. When you are ready, view the results of the query. For more information, see Review XQL query results.

[/only]
