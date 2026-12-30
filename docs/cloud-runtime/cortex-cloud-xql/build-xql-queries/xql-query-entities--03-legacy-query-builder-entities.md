# XQL query entities

Path: Cortex Cloud Runtime Security > Cortex Cloud XQL > Build XQL queries > XQL query entities
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-runtime-security/cortex-cloud-xql/build-xql-queries/xql-query-entities
Products: cortex-cloud-runtime, cortex-cloud
Summary: Learn more about the Cortex Query Language (XQL) entities available in the Query Builder.
Part: 3 of 4
### Legacy Query Builder entities

The **Legacy Query Builder** provides queries for the following types of entities:

* **Process**: Search on process execution and injection by process name, hash, path, command line arguments, and more. See [Create process query](../../cases-and-issues/investigation-and-response/build-xql-queries/legacy-query-builder/create-process-query.md).
* **File**: Search on file creation and modification activity by file name and path. See [Create file query](../../cases-and-issues/investigation-and-response/build-xql-queries/legacy-query-builder/create-file-query.md).
* **Network**: Search network activity by IP address, port, host name, protocol, and more. See [Create network query](../../cases-and-issues/investigation-and-response/build-xql-queries/legacy-query-builder/create-network-query.md).
* **Image Load**: Search on module load into process events by module IDs and more. See [Create image load query](../../cases-and-issues/investigation-and-response/build-xql-queries/legacy-query-builder/create-image-load-query.md).
* **Registry**: Search on registry creation and modification activity by key, key value, path, and data. See [Create registry query](../../cases-and-issues/investigation-and-response/build-xql-queries/legacy-query-builder/create-registry-query.md).
* **Event Log**: Search Windows event logs and Linux system authentication logs by username, log event ID (Windows only), log level, and message. See [Create event log query](../../cases-and-issues/investigation-and-response/build-xql-queries/legacy-query-builder/create-event-log-query.md).
* **Network Connections**: Search security event logs by firewall logs, endpoint raw data over your network. See [Create network connections query](../../cases-and-issues/investigation-and-response/build-xql-queries/legacy-query-builder/create-network-connections-query.md).
* **Authentications**: Search on authentication events by identity, target outcome, and more. See [Create authentication query](../../cases-and-issues/investigation-and-response/build-xql-queries/legacy-query-builder/create-authentication-query.md).
* **All Actions**: Search across all network, registry, file, and process activity by endpoint or process. See [Query across all entities](../../cases-and-issues/investigation-and-response/build-xql-queries/legacy-query-builder/query-across-all-entities.md).

**XQL Search** also provides flexibility for both on-demand query generation and scheduled queries.

**Create authentication query**

From XQL Search, you can investigate authentication activity across all ingested authentication logs and data.

Some examples of authentication queries you can run include:

* Authentication logs by severity
* Authentication logs by the event message
* Authentication logs for a specific source IP address

How to build an authentication query

1. From Cortex Cloud , select **Investigation & Response** → **Search** → **Query Templates**. If the page opens in Default mode, click the vertical ellipsis (⋮) and select **Switch to Legacy mode**.
2. Select **AUTHENTICATION**.
3.  Enter the search criteria for the authentication query.

    By default, Cortex Cloud will return the activity that matches all the criteria you specify. To exclude a value, toggle the **`=`** option to **`=!`**.
4.  Choose when to run the query.

    Select the calendar icon to schedule a query to run on or before a specific date or Run to run the query immediately and view the results in the Query Center.

    While the query is running, you can always navigate away from the page and a notification is sent when the query completes. You can also **Cancel** the query or run a new query, where you have the option to **Run only new query (cancel previous)** or **Run both queries**.
5. When you are ready, view the results of the query. For more information, see [Review XQL query results](../../cases-and-issues/investigation-and-response/build-xql-queries/how-to-build-xql-queries/review-xql-query-results.md).

**Create event log query**

From **XQL Search**, you can search Windows and Linux event log attributes and investigate event logs across endpoints with a Cortex XDR agent installed.

Some examples of event log queries you can run include:

* Critical level messages on specific endpoints.
* Message descriptions with specific keywords on specific endpoints.

How to build an event log query

1. From Cortex Cloud , select **Investigation & Response** → **Search** → **Query Templates**. If the page opens in Default mode, click the vertical ellipsis (⋮) and select **Switch to Legacy mode**.
2. Select **EVENT LOG**.
3.  Enter the search criteria for your Windows or Linux event log query.

    Define any event attributes for which you want to search. By default, Cortex XDR will return the events that match the attribute you specify. To exclude an attribute value, toggle the **`=`** option to **`=!`**. Attributes are:

    * **PROVIDER NAME**: The provider of the event log.
    * **USERNAME**: The username associated with the event.
    * **EVENT ID**: The unique ID of the event.
    * **LEVEL**: The event severity level.
    * **MESSAGE**: The description of the event.

    To specify an additional exception (match this value except), click the **+** to the right of the value and specify the exception value.
4.  (_Optional_) Limit the scope to an endpoint or endpoint attributes:

    Specify one or more of the following attributes: Use a pipe (**|**) to separate multiple values.

    Use an asterisk (**\***) to match any string of characters.

    * **HOST**: **HOST NAME**, **HOST IP** address, **HOST OS**, **HOST MAC ADDRESS**, or **INSTALLATION TYPE**.
    * **INSTALLATION TYPE** can be either Cortex XDR agent or Data Collector.
    * **PROCESS**: **NAME**, **PATH**, **CMD**, **MD5**, **SHA256**, **USER NAME**, **SIGNATURE**, or **PID**.
5.  Specify the time period for which you want to search for events.

    Options are **Last 24H** (hours), **Last 7D** (days), **Last 1M** (month), or select a **Custom** time period.
6.  Choose when to run the query.

    Select the calendar icon to schedule a query to run on or before a specific date or **Run** to run the query immediately and view the results in the **Query Center**.

    While the query is running, you can always navigate away from the page, and a notification is sent when the query completes. You can also **Cancel** the query or run a new query, where you have the option to **Run only new query (cancel previous)** or **Run both queries**.
7. When you are ready, view the results of the query. For more information, see [Review XQL query results](../../cases-and-issues/investigation-and-response/build-xql-queries/how-to-build-xql-queries/review-xql-query-results.md).

**Create file query**

From **XQL Search**, you can investigate connections between file activity and endpoints. It searches your logs and endpoint data for the file activity that you specify. To search for files on endpoints instead of file-related activity, build an XQL query. For more information, see [How to build XQL queries](how-to-build-xql-queries.md).

Some examples of file queries you can run include:

* Files modified on specific endpoints.
* Files related to process activity that exist on specific endpoints.

How to build a file query

1. From Cortex Cloud, select **Investigation & Response** → **Search** → **Query Templates**. If the page opens in Default mode, click the vertical ellipsis (⋮) and select **Switch to Legacy mode**.
2. Select **FILE**.
3. Enter the search criteria for the file events query.
   * File activity: Select the type or types of file activity you want to search: **All**, **Create**, **Read**, **Rename**, **Delete**, or **Write**.
   *   File attributes: Define any additional process attributes for which you want to search. Use a pipe (**`|`**) to separate multiple values (for example **`notepad.exe|chrome.exe`**). By default, Cortex Cloud will return the events that match the attribute you specify. To exclude an attribute value, toggle the **`=`** option to **`=!`**. Attributes are:

       * **NAME**: File name.
       * **PATH**: Path of the file.
       * **PREVIOUS NAME**: Previous name of a file.
       * **PREVIOUS PATH**: Previous path of the file.
       * **MD5**: MD5 hash value of the file.
       * **SHA256**: SHA256 hash value of the file.
       * **ACTION_DISK_DRIVER_NAME**: The driver where the file was created.
       * **FILE_SYSTEM_TYPE**: Operating system type where the file was run.
       * **ACTION_IS_VFS**: Denotes if the file is on a virtual file system on the disk. This is relevant only for files that are written to disk.
       * **DEVICE TYPE**: Type of device used to run the file: Unknown, Fixed, Removable Media, CD-ROM.
       * **DEVICE SERIAL NUMBER**: Serial number of the device type used to run the file.

       To specify an additional exception (match this value except), click the **+** to the right of the value and specify the exception value.
4.  (Optional) Limit the scope to a specific acting process:

    Select **+PROCESS** and specify one or more of the following attributes for the acting (parent) process.

    Use a pipe (**|**) to separate multiple values. Use an asterisk (**\***) to match any string of characters.

    * **NAME**: Name of the parent process.
    * **PATH**: Path to the parent process.
    * **CMD**: Command-line used to initiate the process, including any arguments, up to 128 characters.
    * **MD5**: MD5 hash value of the process.
    * **SHA256**: SHA256 hash value of the process.
    * **USER NAME**: User who executed the process.
    * **SIGNATURE**: Signing status of the parent process: Signature Unavailable, Signed, Invalid Signature, Unsigned, Revoked, Signature Fail.
    * **SIGNER**: Entity that signed the certificate of the parent process.
    * **PID**: Process ID of the parent process.
    * **Run search for process, Causality, and OS actors**—The causality actor—also referred to as the causality group owner (CGO)—is the parent process in the execution chain that the Cortex XDR agent identified as being responsible for initiating the process tree. The OS actor is the parent process that creates an OS process on behalf of a different indicator. By default, this option is enabled to apply the same search criteria to initiating processes. To configure different attributes for the parent or initiate the process, clear this option.
5.  (_Optional_) Limit the scope to an endpoint or endpoint attributes:

    Select **+Host** and specify one or more of the following attributes:

    *   **HOST**: **HOST NAME**, **HOST IP** address, **HOST OS**, **HOST MAC ADDRESS**, or **INSTALLATION TYPE**.

        **INSTALLATION TYPE** can be either Cortex XDR agent or Data Collector.
    * **PROCESS**: **NAME**, **PATH**, **CMD**, **MD5**, **SHA256**, **USER NAME**, **SIGNATURE**, or **PID**.

    Use a pipe (**|**) to separate multiple values. Use an asterisk (**\***) to match any string of characters.
6.  Specify the time period for which you want to search for events.

    Options are **Last 24H** (hours), **Last 7D** (days), **Last 1M** (month), or select a **Custom** time period.
7.  Choose when to run the query.

    Select the calendar icon to schedule a query to run on or before a specific date or **Run** to run the query immediately and view the results in the **Query Center**.

    While the query is running, you can always navigate away from the page and a notification is sent when the query completes. You can also **Cancel** the query or run a new query, where you have the option to **Run only new query (cancel previous)** or **Run both queries**.
8. When you are ready, view the results of the query. For more information, see [Review XQL query results](../../cases-and-issues/investigation-and-response/build-xql-queries/how-to-build-xql-queries/review-xql-query-results.md).

**Create image load query**

From XQL Search, you can investigate connections between image load activity, acting processes, and endpoints.

Some examples of image load queries you can run include:

* Module load into process events by module path or hash.

How to build an image load query

1. From Cortex Cloud , select **Investigation & Response** → **Search** → **Query Templates**. If the page opens in Default mode, click the vertical ellipsis (⋮) and select **Switch to Legacy mode**.
2. Select **IMAGE LOAD**.
3.  Enter the search criteria for the image load activity query.

    * Type of image activity: **All**, **Image Load**, or **Change Page Protection**.
    * Identifying information about the image module: Full **Module Path**, **Module MD5**, or **Module SHA256**.

    By default, Cortex Cloud will return the activity that matches all the criteria you specify. To exclude a value, toggle the **`=`** option to **`=!`**.
4.  (Optional) To limit the scope to a specific source, click the **+** to the right of the value and specify the exception value.

    Specify one or more attributes for the source.

    Use a pipe (**|**) to separate multiple values. Use an asterisk (**\***) to match any string of characters.

    * **NAME**: Name of the parent process.
    * **PATH**: Path to the parent process.
    * **CMD**: Command-line used to initiate the process, including any arguments, up to 128 characters.
    * **MD5**: MD5 hash value of the process.
    * **SHA256**: SHA256 hash value of the process.
    * **USER NAME**: User who executed the process.
    * **SIGNATURE**: Signing status of the parent process: Signature Unavailable, Signed, Invalid Signature, Unsigned, Revoked, Signature Fail.
    * **SIGNER**: Entity that signed the certificate of the parent process.
    * **PID**: Process ID of the parent process.

    **Run search for both the process and the Causality actor**: The causality actor—also referred to as the causality group owner (CGO)—is the parent process in the execution chain that the app identified as being responsible for initiating the process tree. Select this option if you want to apply the same search criteria to the causality actor. If you clear this option, you can then configure different attributes for the causality actor.
5.  (_Optional_) Limit the scope to an endpoint or endpoint attributes:

    Specify one or more of the following attributes: Use a pipe (**|**) to separate multiple values.

    Use an asterisk (**\***) to match any string of characters.

    *   **HOST**: **HOST NAME**, **HOST IP** address, **HOST OS**, **HOST MAC ADDRESS**, or **INSTALLATION TYPE**.

        **INSTALLATION TYPE** can be either Cortex XDR agent or Data Collector.
    * **PROCESS**: **NAME**, **PATH**, **CMD**, **MD5**, **SHA256**, **USER NAME**, **SIGNATURE**, or **PID**.
6.  Specify the time period for which you want to search for events.

    Options are **Last 24H** (hours), **Last 7D** (days), **Last 1M** (month), or select a **Custom** time period.
7.  Choose when to run the query.

    Select the calendar icon to schedule a query to run on or before a specific date or **Run** to run the query immediately and view the results in the **Query Center**.

    While the query is running, you can always navigate away from the page and a notification is sent when the query completes. You can also **Cancel** the query or run a new query, where you have the option to **Run only new query (cancel previous)** or **Run both queries**.
8. When you are ready, view the results of the query. For more information, see [Review XQL query results](../../cases-and-issues/investigation-and-response/build-xql-queries/how-to-build-xql-queries/review-xql-query-results.md).

**Create network connections query**

From XQL Search, you can investigate network events stitched across endpoints and the Palo Alto Networks Next-Generation Firewall logs.

Some examples of a network query you can run include:

* Source and destination of a process.
* Network connections that included a specific App ID
* Processes that created network connections.
* Network connections between specific endpoints.

How to build a network connection query

1. From Cortex Cloud , select **Investigation & Response** → **Search** → **Query Templates**. If the page opens in Default mode, click the vertical ellipsis (⋮) and select **Switch to Legacy mode**.
2. Select **NETWORK CONNECTIONS**.
3. Enter the search criteria for the network events query.
   *   Network attributes: Define any additional process attributes for which you want to search. Use a pipe (**`|`**) to separate multiple values (for example **`80|8080`**). By default, Cortex Cloud will return the events that match the attribute you specify. To exclude an attribute value, toggle the **`=`** option to **`=!`**. Options are:

       * **APP ID**: App ID of the network.
       * **PROTOCOL**: Network transport protocol over which the traffic was sent.
       * **SESSION STATUS**
       * **FW DEVICE NAME**: Firewall device name.
       * **FW RULE**: Firewall rule.
       * **FW SERIAL ID**: Firewall serial ID.
       * **PRODUCT**
       * **VENDOR**

       To specify an additional exception (match this value except), click the **+** to the right of the value and specify the exception value.
4.  (Optional) To limit the scope to a specific source, click the **+** to the right of the value and specify the exception value.

    Specify one or more attributes for the source.

    Use a pipe (**|**) to separate multiple values. Use an asterisk (**\***) to match any string of characters.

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

    Use a pipe (**|**) to separate multiple values. Use an asterisk (**\***) to match any string of characters.

    Specify one or more of the following attributes:

    * **REMOTE IP**: IP address of the destination.
    * **COUNTRY**: Country of the destination.
    * Destination **TARGET HOST**,**NAME**, **PORT**, **HOST NAME**, **PROCESS USER NAME**, **HOST IP**, **CMD**, **HOST OS**, **MD5**, **PROCESS PATH**, **USER ID**, **SHA256**, **SIGNATURE**, or **PID**
6.  Specify the time period for which you want to search for events.

    Options are **Last 24H** (hours), **Last 7D** (days), **Last 1M** (month), or select a **Custom** time period.
7.  Choose when to run the query.

    Select the calendar icon to schedule a query to run on or before a specific date or **Run** to run the query immediately and view the results in the **Query Center**.

