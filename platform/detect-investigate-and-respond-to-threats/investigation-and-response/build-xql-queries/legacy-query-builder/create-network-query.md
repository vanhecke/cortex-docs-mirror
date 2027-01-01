# Create network query
> Create legacy network queries to investigate network activity in Cortex XSIAM.
Applies to: XSIAM
Other versions: XDR `../../../../reference-and-developer-docs/cortex-xdr-xql/build-xql-queries/legacy-query-builder/create-network-query.md`; XDR `../../../investigate-and-respond-to-cases/build-xql-queries/legacy-query-builder/create-network-query.md`; XSIAM CLOUD-PM CLOUD-RT AGENTIX `../../../../reference-and-developer-docs/cortex-agentix-xql/build-xql-queries/legacy-query-builder/create-network-query.md`
src: cortex-xsiam/detect-investigate-and-respond-to-threats/investigation-and-response/build-xql-queries/legacy-query-builder/create-network-query

From XQL Search, you can investigate connections between network activity, acting processes, and endpoints.

Some examples of a network query you can run include:

* Network connections to or from a specific IP address and port number.
* Processes that created network connections.
* Network connections between specific endpoints.

### How to build a network query

1. From Cortex XSIAM, select **Investigation & Response** → **Search** → **Query Templates**. If the page opens in Default mode, click the vertical ellipsis (⋮) and select **Switch to Legacy mode**.
2. Select **NETWORK**.
3. Enter the search criteria for the network events query.
   * Network traffic type: Select the type or types of network traffic issues you want to search: **Incoming**, **Outgoing**, or **Failed**.
   *   Network attributes: Define any additional process attributes for which you want to search. Use a pipe (**`|`**) to separate multiple values (for example **`80|8080`**). By default, Cortex XSIAM will return the events that match the attribute you specify. To exclude an attribute value, toggle the **`=`** option to **`=!`**. Options are:

       * **REMOTE COUNTRY**: Country from which the remote IP address originated.
       *   **REMOTE IP**: Remote IP address related to the communication.

           When you run the query, depending on the outcome of the results, the value specified in this field might be displayed in the `dst_ip` field in the query results. This occurs if an RDP event is recorded whereby a user connected from the source IP to the destination IP.

       * **REMOTE PORT**: Remote port used to make the connection.
       * **LOCAL IP**: Local IP address related to the communication. Matches can return additional data if a machine has more than one NIC.
       * **LOCAL PORT**: Local port used to make the connection.
       * **PROTOCOL**: Network transport protocol over which the traffic was sent.

[shared B0048]

    Specify one or more attributes for the source.

[shared B0049]

    * **NAME**: Name of the parent process.
    * **PATH**: Path to the parent process.
    * **CMD**: Command-line used to initiate the process, including any arguments, up to 128 characters.
    * **MD5**: MD5 hash value of the process.
    * **SHA256**: SHA256 hash value of the process.
    * **USER NAME**: User who executed the process.
    * **SIGNATURE**: Signing status of the parent process: Signature Unavailable, Signed, Invalid Signature, Unsigned, Revoked, Signature Fail.
    * **SIGNER**: Entity that signed the certificate of the parent process.
    * **PID**: Process ID of the parent process.
    * **Run search for process, Causality, and OS actors**: The causality actor—also referred to as the causality group owner (CGO)—is the parent process in the execution chain that the Cortex XDR agent identified as being responsible for initiating the process tree. The OS actor is the parent process that creates an OS process on behalf of a different indicator. By default, this option is enabled to apply the same search criteria to initiating processes. To configure different attributes for the parent or initiate the process, clear this option.
5.  (_Optional_) Limit the scope to an endpoint or endpoint attributes:

[shared B0050 B0051 B0052 B0053 B0054]

    While the query is running, you can always navigate away from the page and a notification is sent when the query completes. You can also **Cancel** the query or run a new query, where you have the option to **Run only new query (cancel previous)** or **Run both queries**.
8. When you are ready, view the results of the query. For more information, see [Review XQL query results](../how-to-build-xql-queries/review-xql-query-results.md).
